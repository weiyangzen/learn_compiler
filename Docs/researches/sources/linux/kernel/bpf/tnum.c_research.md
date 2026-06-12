# Research: sources/linux/kernel/bpf/tnum.c

## Purpose

`tnum.c` implements tracked numbers, a compact abstract domain for values whose bits can be known zero, known one, or unknown. BPF verifier code uses this representation to reason about possible register and scalar values without enumerating every concrete value.

## Important APIs/Data Structures

- `struct tnum` contains `value` for known-one bits and `mask` for unknown bits. Known-zero bits are clear in both fields.
- `tnum_unknown` represents a completely unknown 64-bit value.
- Constructors: `tnum_const()` and `tnum_range()`.
- Bit/arithmetic transfer functions: `tnum_lshift()`, `tnum_rshift()`, `tnum_arshift()`, `tnum_add()`, `tnum_sub()`, `tnum_neg()`, `tnum_and()`, `tnum_or()`, `tnum_xor()`, and `tnum_mul()`.
- Set operations and predicates: `tnum_overlap()`, `tnum_intersect()`, `tnum_union()`, `tnum_in()`, `tnum_is_aligned()`.
- Width/subregister helpers: `tnum_cast()`, `tnum_subreg()`, `tnum_clear_subreg()`, `tnum_with_subreg()`, `tnum_const_subreg()`.
- Formatting and enumeration helpers: `tnum_sbin()` and `tnum_step()`.
- Byte-swap helpers: `tnum_bswap16()`, `tnum_bswap32()`, and `tnum_bswap64()`.

## Control Flow

Most functions are pure value transformations. Constructors initialize `(value, mask)` directly or derive an enclosing mask from a min/max range. Shifts move both `value` and `mask`; arithmetic operations calculate carry/borrow uncertainty and clear known bits that are no longer certain.

Logical operations combine known and unknown bits with conservative rules. `tnum_mul()` is the only loop-heavy transfer function: it performs long multiplication by consuming the low bit of one operand, adding the shifted second operand when the bit is known one, and unioning the add/no-add cases when the bit is unknown.

`tnum_step()` walks the represented set. Given a value `z`, it returns the smallest represented member greater than `z`, with early returns for below-minimum and at-or-above-maximum inputs. It computes a masked increment so carries skip non-mask positions.

## Dependencies

The file depends only on core kernel helpers from `linux/kernel.h`, `linux/tnum.h`, and byte swapping from `linux/swab.h`. It assumes standard 64-bit unsigned arithmetic wrapping and uses bit-scan helpers such as `fls64()`.

## Integration Points

The primary integration point is the BPF verifier's scalar range and bit-precision analysis. Subregister helpers map directly to BPF's 32-bit ALU semantics, while alignment and membership checks support verifier proofs around pointer arithmetic, bounds checks, and map access safety.

## Risks

Overly precise but unsound transfer functions would be a verifier security risk, while overly broad masks can cause valid programs to be rejected. Edge cases include shifts by full width, arithmetic sign propagation in `tnum_arshift()`, the `1ULL << 64` special case in `tnum_range()`, and `tnum_cast()` when size implies a 64-bit mask. `tnum_intersect()` documents that contradictory known bits produce a known one rather than reporting an empty set, so callers must not treat it as a strict satisfiability check.

## Test/Build Signals

Build coverage is straightforward because this file has no config-gated sections. Useful tests are verifier selftests that exercise scalar arithmetic, subregister writes, byte swaps, alignment checks, and range narrowing. Focused unit-style checks should validate arithmetic identities for constants, conservative containment for ranges and unions, multiplication with unknown low bits, and `tnum_step()` boundary cases.
