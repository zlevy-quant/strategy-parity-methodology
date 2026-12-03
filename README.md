# Parity Before Optimization

*A disciplined approach to validating a research trading strategy before optimization.*

This repository documents the methodology behind a cross-language strategy parity and
validation engine: proving a Python/Backtrader reimplementation reproduces a research
(PineScript) reference strategy trade for trade, before any parameters are tuned. The
full engine is private and available on request under NDA; this is the public write-up
of the approach.

Author: Zahava Levy

## The problem

A rule-based trading strategy was ported from a research charting environment into a
Python backtesting framework. The Python version did not initially behave the same way
as the reference strategy. Before tuning any parameters, the work shifted to parity
validation: could the Python implementation reproduce the intended strategy behavior
consistently and explainably?

## Method

- Selected three short validation windows, including the first known divergence and two additional comparison samples
- Added per-bar diagnostics so signal qualification, sizing, entries, stops, targets, exits, and pending-order behavior could be inspected directly
- Compared Python-side behavior against the reference implementation at the decision level, not just the trade-summary level
- Organized validation across six areas: signal gating, rolling indicators, bar qualification, session handling, stop/target construction, and pending-entry lifecycle
- Applied corrections in discrete passes and regression-tested each pass before moving to the next
- Removed Python-side filters and controls that had no counterpart in the reference specification

## Kinds of drift observed

- **Filter drift:** the port included gating logic not present in the reference, silently excluding valid setups
- **Sizing drift:** the Python implementation used a different sizing model than the reference
- **Default drift:** some intermediate defaults were stricter than the reference strategy's intended defaults
- **State drift:** edge-case re-entry behavior differed because state handling was weaker than in the reference
- **Indicator drift:** a key rolling-range calculation was implemented differently from the original strategy logic

## Why parity before optimization matters

Optimization on a drifted implementation tunes parameters to translation artifacts, not
to the intended strategy logic. A credible optimization process starts with a frozen
parity baseline that is behaviorally close enough to the reference to serve as the
correct foundation for validation, walk-forward testing, and later production promotion.

## Pipeline

![Parity validation pipeline](pipeline.svg)
