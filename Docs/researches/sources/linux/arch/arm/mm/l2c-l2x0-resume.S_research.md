# Research: sources/linux/arch/arm/mm/l2c-l2x0-resume.S

## Purpose
- Contains the early assembly resume path for restoring an L2C-310/L2X0 outer cache controller before the full kernel runtime environment is available.

## Important APIs/Data Structures
- Assembly entry point `l2c310_early_resume`.
- Uses `ENTRY()`/assembler macros and L2X0 register offsets from `asm/hardware/cache-l2x0.h`.

## Control Flow
- The routine runs in resume context, programs key L2 controller registers directly, invalidates/synchronizes controller state as required by the hardware resume sequence, and returns without depending on normal C runtime services.
- As assembly resume code, it assumes the caller has already provided the necessary register/context contract.

## Dependencies
- Depends on ARM assembler support macros and the L2X0 hardware register definitions.
- Used by power-management code that resumes from low-power states before generic cache management is safe.

## Integration Points
- Complements higher-level outer-cache helpers in `l2c-common.c` and SoC suspend/resume flows.
- Provides the earliest possible reinitialization point for the L2 controller.

## Risks
- Resume assembly is unforgiving: wrong register programming or calling convention assumptions can leave the system hung before the kernel can log anything.
- Hardware-sequence changes must be validated against the specific L2 controller revision.

## Test/Build Signals
- Build coverage depends on the outer-cache/L2X0 support path.
- Runtime failure typically appears as resume hangs or post-resume memory corruption.
