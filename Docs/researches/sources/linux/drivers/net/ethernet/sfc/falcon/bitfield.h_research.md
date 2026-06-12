# Research: sources/linux/drivers/net/ethernet/sfc/falcon/bitfield.h

## Purpose

This header provides Falcon EF4 bitfield access primitives for hardware register and descriptor values up to 128 bits wide. It abstracts little-endian NIC fields into dword, qword, and oword containers and supplies macros for extraction, population, in-place field updates, formatting, zero/all-ones tests, and static initialization.

## Important APIs/data structures

- `ef4_dword_t`, `ef4_qword_t`, and `ef4_oword_t` represent 32-bit, 64-bit, and 128-bit little-endian hardware quantities.
- Field metadata macros such as `EF4_LOW_BIT()`, `EF4_WIDTH()`, `EF4_HIGH_BIT()`, `EF4_MASK32()`, and `EF4_MASK64()` convert generated field names into bit ranges and masks.
- Extraction macros include `EF4_DWORD_FIELD()`, `EF4_QWORD_FIELD()`, `EF4_OWORD_FIELD()`, and their 32-bit/64-bit implementation variants.
- Population macros include `EF4_POPULATE_DWORD_*()`, `EF4_POPULATE_QWORD_*()`, `EF4_POPULATE_OWORD_*()`, `EF4_ZERO_*()`, and `EF4_SET_*()` forms.
- Read-modify-write helpers include `EF4_SET_DWORD_FIELD()`, `EF4_SET_QWORD_FIELD()`, `EF4_SET_OWORD_FIELD()`, `EF4_INVERT_OWORD()`, `EF4_AND_OWORD()`, and `EF4_OR_OWORD()`.
- Print helpers `EF4_DWORD_FMT`, `EF4_QWORD_FMT`, `EF4_OWORD_FMT` and value expanders support debug output.

## Control flow

All behavior is macro-expanded at compile time. Extraction converts little-endian elements to CPU order, shifts the requested bit range into bit zero, combines contributing 32-bit or 64-bit chunks, and masks the result. Population computes each hardware word by OR-ing up to ten field/value pairs that overlap that word. In-place setters clear the target mask in existing storage and OR in the newly encoded value.

## Dependencies

The header depends on kernel integer and endian types such as `u32`, `u64`, `__le32`, `__le64`, `dma_addr_t`, `BITS_PER_LONG`, `cpu_to_le32()`, `cpu_to_le64()`, `le32_to_cpu()`, and `le64_to_cpu()`. It also depends on generated or hand-written field definitions following the `<FIELD>_LBN` and `<FIELD>_WIDTH` naming convention.

## Integration points

This file is a low-level dependency for Falcon register, descriptor, and NIC control code. Other Falcon headers and C files use it to build hardware command words and read fields from DMA descriptors or MMIO register snapshots while preserving the NIC's little-endian layout.

## Risks

- Macro arguments may be evaluated multiple times in some helper layers, so callers should avoid side-effecting expressions.
- Field widths beyond the documented 32-bit or 64-bit mask helper limits can produce invalid shifts.
- Correctness depends on field metadata being accurate and on callers choosing dword/qword/oword forms that match the hardware layout.
- The 32-bit versus 64-bit macro selection changes implementation strategy based on `BITS_PER_LONG`; both paths need build coverage.

## Test/build signals

Primary validation is successful compilation of Falcon register users on both 32-bit and 64-bit architectures. Runtime signals include correct register programming, descriptor parsing, debug register dumps with expected endian order, and absence of compiler warnings about shift widths. Static build coverage should include paths that use populate, extract, and in-place set macros.
