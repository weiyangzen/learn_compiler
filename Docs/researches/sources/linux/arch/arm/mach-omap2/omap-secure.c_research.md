# Research: sources/linux/arch/arm/mach-omap2/omap-secure.c

## Purpose
Provides the C-side secure-call infrastructure for OMAP platforms, including secure dispatcher wrappers, OP-TEE/SMCCC detection, secure RAM reservation, RX-51 PPA helpers, and a CPU-PM notifier used on secure OMAP4 devices.

## Important APIs/Data Structures
- `u32 omap_secure_dispatcher(...)` packages secure HAL calls via `omap_smc2()`.
- `void omap_smccc_smc(u32 fn, u32 arg)` and `void omap_smc1(u32 fn, u32 arg)` abstract SMCCC versus legacy ROM SMC calling.
- `int __init omap_secure_ram_reserve_memblock(void)` reserves secure RAM save space.
- `u32 omap3_save_secure_ram(void *addr, int size)` is the OMAP3 secure-RAM save helper.
- RX-51 helpers: `rx51_secure_update_aux_cr()` and `rx51_secure_rng_call()`.
- State: `omap_secure_memblock_base` and `bool optee_available`.

## Control Flow
Initialization begins with `omap_secure_init()`, which checks for an enabled `/firmware/optee` node and sets `optee_available`. Later secure operations either call `omap_smc1()` for one-argument monitor services or `omap_secure_dispatcher()` for HAL/PPA-style services. The dispatcher stores parameters in a per-CPU buffer, flushes cache state, translates to a physical address, and invokes `omap_smc2()`. RX-51 has a separate path using `omap_smc3()` and explicit local IRQ/FIQ masking. `secure_pm_init()` registers a CPU-PM notifier for non-GP OMAP44xx devices so that on `CPU_CLUSTER_PM_EXIT` a dummy secure dispatcher call updates the ROM return address after CPU1 wakeup.

## Dependencies
- ARM SMCCC support, legacy OMAP SMC assembly stubs, cache maintenance, CPU-PM notifications, memblock allocation, and device-tree probing.
- SoC type/revision information via `omap_type()` and `soc_is_omap44xx()`.
- Function prototypes and constants from `omap-secure.h`.

## Integration Points
- Used by SMP, wakeupgen, low-power, and L2-cache code for secure monitor interactions.
- `optee_available` changes calling convention globally for `omap_smc1()`.
- Secure RAM reservation participates in broader suspend/low-power infrastructure even though the allocated base is only stored locally here.

## Risks
- Secure-call parameter passing depends on cache clean and physical-address correctness; bugs can fail silently in firmware.
- The notifier only runs on secure OMAP44xx types, so device-type detection errors change PM behavior materially.
- The reserved memblock base is not exposed in this file, so external users must rely on side effects or other plumbing not visible here.

## Test/Build Signals
- Runtime warnings from `omap_smccc_smc()` expose failing secure calls.
- `omap_arch_initcall(secure_pm_init)` and `CONFIG_PM`/`CONFIG_ARCH_OMAP3` conditionals indicate distinct build-time behavior across families.
