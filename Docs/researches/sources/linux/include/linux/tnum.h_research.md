# Research: sources/linux/include/linux/tnum.h

## Purpose
Declares tracked-number operations that represent known and unknown bits for verifier-style abstract interpretation.

## Important APIs/Data Structures
`struct tnum` has `value` for known-one bits and `mask` for unknown bits. Constructors include `tnum_const()`, `tnum_unknown`, and `tnum_range()`. Operations include shifts, arithmetic, bitwise ops, multiplication, overlap, intersection, union, casts, byte swaps, alignment, subset testing, formatting, subregister helpers, and `tnum_step()`.

## Control Flow
Static analysis code propagates uncertainty through operations by calling tnum helpers instead of evaluating concrete integers. Predicates refine or compare possible value sets; formatters render state for diagnostics.

## Dependencies
The header depends on kernel integer and size types.

## Integration Points
The eBPF verifier and other abstract interpreters can use tnums to reason about possible register values, alignment, and subregister state.

## Risks
`tnum_range()` may overapproximate and include values outside the requested interval. `tnum_in()` can return true for such overapproximated ranges. Consumers must understand that tnums represent sets conservatively, not exact arbitrary ranges.

## Test/Build Signals
Unit tests should cover arithmetic propagation, range overapproximation, subset tests, alignment, subregister operations, byte swaps, formatting, and `tnum_step()` enumeration behavior.
