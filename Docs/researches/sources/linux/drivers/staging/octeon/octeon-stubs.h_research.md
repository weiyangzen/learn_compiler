# Research: sources/linux/drivers/staging/octeon/octeon-stubs.h

## Purpose
Provides compile-test stand-ins for Octeon architecture constants, register unions, helper enums, WQE structures, and inline functions when building outside `CONFIG_CAVIUM_OCTEON_SOC`.

## Important APIs/Data Structures
Defines IRQ numbers, FPA/FAU/CSR constants, `union cvmx_*` register layouts, `struct cvmx_wqe`, `union cvmx_buf_ptr`, `union cvmx_helper_link_info`, helper enums for interface modes, POW wait/tag types, PKO locks/status, and many stubbed CVMX functions.

## Control Flow
Most inline functions return neutral values, no-op, or NULL. Interface enumeration returns small synthetic values, and simulation mode returns true. No real hardware access occurs.

## Dependencies
Used only through `octeon-ethernet.h` when native Octeon headers are unavailable.

## Integration Points
Allows the staging driver to compile under `COMPILE_TEST` on non-Octeon architectures.

## Risks
Stubs cannot validate runtime semantics, timing, interrupts, hardware queue behavior, or real register layouts. Some stand-ins are intentionally minimal and may mask native-only build errors. Duplicate enum values and no-op helpers should not be treated as documentation of hardware behavior.

## Test/Build Signals
Non-Octeon compile-test should build the driver without architecture headers; no runtime test should rely on these stubs for functional Ethernet behavior.
