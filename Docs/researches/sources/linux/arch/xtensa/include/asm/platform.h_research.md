# Research: sources/linux/arch/xtensa/include/asm/platform.h

## Purpose
- Declares the platform hook surface that board support code can override before generic Xtensa kernel code has full services available.

## Important APIs/Data Structures
- Initialization hooks: `platform_init(bp_tag_t *)` and `platform_setup(char **)`.
- Runtime hooks: `platform_idle()`, `platform_calibrate_ccount()`, and the reset entry `cpu_reset()`.

## Control Flow
- Generic boot code calls `platform_init()` before MMU setup and `platform_setup()` during `setup_arch()`.
- Idle and timer calibration paths defer to these hooks when a platform-specific implementation is linked in.

## Dependencies
- Depends on `linux/types.h` and `asm/bootparam.h` for the boot-parameter tag type.

## Integration Points
- Implemented by platform code and consumed by `kernel/platform.c`, `kernel/process.c`, and early boot setup code.

## Risks
- These hooks run at sensitive points such as pre-MMU boot and CPU reset, so any ABI drift between declarations and implementations is high impact.

## Test/Build Signals
- Build signal is successful weak-symbol override or fallback linkage.
- Runtime signals are correct board initialization, low-power idle behavior, and CPU frequency calibration on platforms that supply custom code.
