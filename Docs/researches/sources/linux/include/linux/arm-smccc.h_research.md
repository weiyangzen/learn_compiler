# Research: sources/linux/include/linux/arm-smccc.h

## Purpose
This header defines the Linux interface to the ARM SMC Calling Convention (SMCCC). It provides function ID construction, standard call IDs, return codes, conduit discovery, result structures, and SMC/HVC invocation wrappers for SMCCC versions 1.0 through 1.2.

## Important APIs and Data Structures
Core macros include `ARM_SMCCC_CALL_VAL()`, `ARM_SMCCC_IS_FAST_CALL()`, `ARM_SMCCC_IS_64()`, `ARM_SMCCC_FUNC_NUM()`, and `ARM_SMCCC_OWNER_NUM()`. The file defines owners, architecture service IDs, workaround IDs, KVM vendor hypervisor IDs, paravirtual time IDs, TRNG IDs, and common return codes such as `SMCCC_RET_NOT_SUPPORTED`. Public types include `enum arm_smccc_conduit`, `struct arm_smccc_res`, ARM64-only `struct arm_smccc_1_2_regs`, and `struct arm_smccc_quirk`. APIs include `arm_smccc_1_1_get_conduit()`, `arm_smccc_get_version()`, `arm_smccc_version_init()`, SoC ID helpers, hypervisor UUID checks, raw `__arm_smccc_smc()`/`__arm_smccc_hvc()`, and versioned invocation macros.

## Control Flow
For SMCCC v1.0-style calls, callers use raw SMC/HVC helpers or wrappers that append a null quirk. SMCCC v1.1 macros bind arguments to architectural registers, emit a volatile `smc #0` or `hvc #0` instruction, and copy return registers into `struct arm_smccc_res` when supplied. `arm_smccc_1_1_invoke()` selects HVC or SMC by calling `arm_smccc_1_1_get_conduit()` and writes `SMCCC_RET_NOT_SUPPORTED` when no conduit exists. ARM64 `arm_smccc_1_2_invoke()` performs the same conduit switch for `a0` through `a17` register blocks.

## Dependencies
The header depends on `linux/args.h` for variadic macro dispatch, `linux/init.h`, `linux/uuid.h` for C builds, `uapi/linux/const.h`, `linux/linkage.h`, and `linux/types.h`. ARM32 builds include `asm/opcodes-sec.h` and `asm/opcodes-virt.h`; ARM64 uses literal instruction strings. Availability depends on `CONFIG_HAVE_ARM_SMCCC` and `CONFIG_ARM64`.

## Integration Points
This is the central integration point for secure monitor calls, hypervisor calls, firmware workarounds, KVM vendor services, protected KVM memory calls, paravirtual time, TRNG, SoC ID, and firmware feature discovery. Higher-level firmware drivers should build function IDs with these macros and invoke calls through the conduit-aware helpers.

## Risks
Register binding and variadic macro counting are fragile: arguments must match the expected SMCCC register ABI and optional result pointer placement. Calling a service before conduit/version initialization can produce `SMCCC_RET_NOT_SUPPORTED`. Workaround and vendor IDs are security-sensitive; using the wrong call ID or 32/64-bit convention can fail silently or affect firmware state. Disabled `CONFIG_HAVE_ARM_SMCCC` stubs zero results for raw SMC, so callers must explicitly check feature availability.

## Test and Build Signals
Build signals include ARM, ARM64, and no-SMCCC configurations compiling macro call sites. Runtime signals include correct SMCCC version detection, conduit selection, architecture feature queries, firmware workaround return values, KVM UUID detection, TRNG responses, and no register clobber regressions around inline assembly calls.
