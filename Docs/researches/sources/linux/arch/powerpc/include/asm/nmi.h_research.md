# Research: sources/linux/arch/powerpc/include/asm/nmi.h

## Purpose
Declares a small PowerPC NMI/watchdog interface. It mainly exposes the soft-NMI watchdog hook when configured and always declares the hypervisor NMI nonrecoverable check helper.

## Important APIs/Data Structures
Important APIs are `soft_nmi_interrupt()`, `watchdog_hardlockup_set_timeout_pct()`, and `hv_nmi_check_nonrecoverable()`. When `CONFIG_PPC_WATCHDOG` is disabled, the timeout setter becomes an empty inline stub.

## Control Flow
Runtime flow is configuration-dependent: watchdog code may tune hardlockup timeouts or route interrupts into `soft_nmi_interrupt()`, while hypervisor-originated NMI handlers can call `hv_nmi_check_nonrecoverable()` to classify fatal conditions.

## Dependencies
Dependencies include `pt_regs`, 64-bit integer types for timeout percentages, watchdog configuration, and the hypervisor NMI implementation elsewhere in the architecture tree.

## Integration Points
Integration points are watchdog hardlockup detection and hypervisor NMI processing paths.

## Risks
Risk is small in the header, but the stubbed timeout setter means callers must not rely on side effects when watchdog support is absent. NMI paths are also inherently sensitive because they run in exceptional contexts.

## Test/Build Signals
Build signals should cover watchdog-enabled and watchdog-disabled kernels. Runtime validation should include hardlockup watchdog tuning and NMI classification on platforms that can generate the relevant interrupts.
