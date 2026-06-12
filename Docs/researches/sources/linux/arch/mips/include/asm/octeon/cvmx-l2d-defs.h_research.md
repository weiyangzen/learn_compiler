# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-l2d-defs.h

## Purpose
Defines the small register surface for the L2 data array’s error and fuse state. This header is a focused hardware contract for ECC handling and fused configuration visibility.

## Important APIs/Data Structures
- CSR macros: `CVMX_L2D_ERR` and `CVMX_L2D_FUS3`.
- `union cvmx_l2d_err` exposes ECC enable, interrupt enable, single-bit and double-bit error state, and a `bmhclsel` control bit.
- `union cvmx_l2d_fus3` exposes fuse-related fields such as `ema_ctl` and `q3fus`.

## Control Flow
There is no algorithm in the header. Software reads or writes `CVMX_L2D_ERR` to configure or observe ECC behavior, and it reads `CVMX_L2D_FUS3` to understand fused hardware characteristics that may affect operation or tuning. These are typically side-band diagnostics or initialization checks rather than steady-state fast-path controls.

## Dependencies
- Uses `__BITFIELD_FIELD` in its unions, so it expects the surrounding include stack to supply the bitfield helper macros.
- Depends on CSR access helpers external to the header.
- Has no direct include lines of its own, so it is designed to be lightweight within a larger Octeon include context.

## Integration Points
- Consumed by L2 error handling, diagnostics, and possibly manufacturing or board characterization code.
- Complements the broader L2 controller headers by focusing specifically on the data-array side of cache ECC state.

## Risks
- ECC control bits are low-level and global; disabling or misreporting them can hide corruption rather than merely affect observability.
- Fuse fields are hardware-identity data, so misinterpreting them can lead higher layers to assume the wrong memory-array characteristics.

## Test/Build Signals
- Build-time checks are limited to union and macro usage compiling cleanly.
- Runtime signals include expected ECC interrupt behavior, correct reporting of single- and double-bit errors, and coherent fuse-state reads on supported hardware.
