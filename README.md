# Fixed-Income Product Reporting with the Visitor Pattern

An object-oriented reporting layer that converts fixed-income products and portfolios into consistent, human-readable tabular summaries.

## Project Overview

The project applies Python's visitor and single-dispatch patterns to separate reporting logic from product classes. One visitor handles bullet cash flows, fixed-accrual cash flows, overnight-index cash flows, RFR swaps, and nested portfolios.

## My Contributions

- Implemented type-specific visitor dispatch for core linear fixed-income products.
- Exposed product dates, currencies, notionals, rates, conventions, indices, and payment terms in a normalized report.
- Added recursive portfolio reporting while preserving element boundaries.
- Kept product classes focused on domain state by moving display logic into a dedicated visitor.
- Validated the visitor output across individual products and portfolios in the assignment notebook.

## Repository Structure

- [`fixedincomelib/product/product_display_visitor.py`](fixedincomelib/product/product_display_visitor.py): reporting visitor
- [`fixedincomelib/product/linear_products.py`](fixedincomelib/product/linear_products.py): product definitions
- [`Assignment/Assignment4.ipynb`](Assignment/Assignment4.ipynb): examples and validation

## Technology

Python, pandas, QuantLib, `singledispatchmethod`, visitor pattern, and portfolio composition.

## Run

Open [`Assignment/Assignment4.ipynb`](Assignment/Assignment4.ipynb) in a Python environment containing pandas, QuantLib, and Jupyter, then run the notebook from top to bottom.

## Attribution

This repository contains coursework developed from the NYU FRE-GY 9743 Quantitative Finance course framework. The Assignment 4 reporting extensions summarized under **My Contributions** represent my implementation work.
