# Research: sources/linux/arch/riscv/lib/csum.c

## Purpose
Implements optimized Internet checksum helpers for RISC-V, including IPv6 pseudo-header folding and generic byte-buffer checksum accumulation with alignment and optional ZBB acceleration.

## Important APIs/data structures
- `csum_ipv6_magic()` on RV64.
- Internal helpers `do_csum_common()`, `do_csum_with_alignment()`, and `do_csum_no_alignment()`.
- Runtime feature test `riscv_has_extension_likely(RISCV_ISA_EXT_ZBB)`.

## Control flow
- The common helper accumulates machine-word chunks plus carry tracking, then trims over-read tail bytes.
- The aligned and non-aligned frontends choose how to read the initial data and how to fold the partial sum based on pointer alignment and hardware behavior.
- ZBB-enabled paths use rotate/reverse byte instructions to accelerate checksum folding and endianness adjustment.
- `csum_ipv6_magic()` sums the IPv6 addresses, length, protocol, then folds to `__sum16`.

## Dependencies
- Networking checksum types from `net/checksum.h`.
- KASAN read checks on unchecked raw memory access paths.
- Optional ZBB and toolchain support.

## Integration points
- Used by networking stack code that expects architecture checksum primitives.
- Exported `csum_ipv6_magic()` is a standard kernel checksum entry point.

## Risks
- Deliberate over-read behavior near buffer boundaries depends on valid surrounding addressability and KASAN annotations.
- Multiple fast paths must preserve byte-order semantics across RV32/RV64 and endian variants.

## Test/build signals
- Build/runtime variation depends on `CONFIG_32BIT`, `CONFIG_RISCV_ISA_ZBB`, and toolchain ZBB support.
- Signals include passing network checksum self-tests and correct behavior on aligned/misaligned buffers.
