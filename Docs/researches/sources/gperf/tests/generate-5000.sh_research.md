# Research: sources/gperf/tests/generate-5000.sh

## Purpose

This shell helper regenerates the large synthetic key corpus used by `5000.gperf`. It exists so maintainers can recreate the stress fixture instead of editing thousands of opaque keys by hand.

## Important APIs/data structures

The script's only interface is its command line: run it and it prints 5,000 random numbers encoded in base 36 using CLISP.

## Control flow

Execution is a single `clisp -q -x` form containing `(dotimes (i 5000) ...)`. Each iteration writes one random value and then emits a newline with `terpri`.

## Dependencies

It depends on `clisp` being installed and on Common Lisp's `random` and `write` behavior matching the historical expectation for the corpus format.

## Integration points

The output is intended to become `5000.gperf`, which `Makefile.in` then consumes in `check-large`.

## Risks

The generator is intentionally non-deterministic, so rerunning it will rewrite the corpus and likely invalidate the checked-in expected output files. That makes it a maintenance tool, not a routine build step.

## Test/build signals

There is no direct automated signal in this subset. The practical check is whether regenerated output still lets `check-large` produce the expected or intentionally refreshed result.
