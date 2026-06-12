# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-errata.c

## Purpose
Carries targeted helper-layer workarounds for documented Octeon silicon errata. In this file the only implemented fix disables the broken second-order CDR logic on CN52XX pass 1 QLMs.

## Important APIs/Data Structures
- `__cvmx_helper_errata_qlm_disable_2nd_order_cdr(int qlm)`: exported workaround entry point.
- The routine uses the QLM JTAG helper APIs rather than local state structures.

## Control Flow
The function initializes the internal QLM JTAG path, then iterates over all four lanes in the target QLM. For each lane it shifts a 268-bit lane configuration image into the shared JTAG chain, only setting the bitfields described by errata G-720: `cfg_cdr_incx<67:64>=3` and `cfg_cdr_secord<77>=1`. Remaining bits are explicitly shifted as zeroes. After all four lane images are loaded, `cvmx_helper_qlm_jtag_update()` commits the new chain contents.

## Dependencies
Depends on low-level JTAG primitives from `cvmx-helper-jtag.h` and on chip-model selection performed by callers. There is no internal guard checking the running model; the expectation is that higher-level initialization calls this only for affected parts.

## Integration Points
`cvmx_helper_initialize_packet_io_global()` invokes this workaround on CN52XX pass 1.0 before interface initialization, so the fix is part of early packet-I/O bring-up.

## Risks
This path directly reprograms QLM analog settings. If called on the wrong model, wrong QLM, or at the wrong time, it can destabilize link training. Because the sequence is hardcoded bit-by-bit, any mismatch between the documented chain layout and silicon revision would silently program the wrong fields.

## Test/Build Signals
Build/runtime evidence is limited to successful symbol export and the absence of subsequent link-training failures. There are no assertions or debug prints in the file, so most validation comes indirectly from higher-level bring-up succeeding on affected CN52XX pass 1 systems.
