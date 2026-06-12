# Research: sources/linux/drivers/firmware/trusted_foundations.c

## Purpose
This file registers ARM Trusted Foundations firmware operations for platforms that expose the `tlm,trusted-foundations` device-tree node. It routes CPU boot address setup, idle preparation, and optional L2X0 secure cache control through secure monitor calls.

## Important APIs and Data Structures
- `tf_generic_smc()` is the central inline-assembly SMC wrapper. It passes the operation type and two arguments in ARM registers and preserves caller-saved context around `smc #0`.
- `tf_set_cpu_boot_addr()` stores the CPU boot address and sends `TF_SET_CPU_BOOT_ADDR_SMC`.
- `tf_prepare_idle()` maps Trusted Foundations PM modes to secure firmware constants for LP0, LP1, LP1 without memory-controller clock, LP2, and LP2 without L2 flush.
- Under `CONFIG_CACHE_L2X0`, `tf_cache_write_sec()` implements secure writes for L2X0 enable/disable operations and `tf_init_cache()` installs it in `outer_cache.write_sec`.
- `trusted_foundations_ops` is the registered `struct firmware_ops` implementation.

## Control Flow
`of_register_trusted_foundations()` searches device tree for `tlm,trusted-foundations`, reads required version properties, and calls `register_trusted_foundations()`. Registration ignores version values for now and installs `trusted_foundations_ops` globally with `register_firmware_ops()`.

At runtime, ARM firmware hooks call into the registered ops. Boot address setup updates `cpu_boot_addr` and sends an SMC. Idle preparation sends the mode-specific SMC and records `tf_idle_mode`. L2X0 cache secure writes translate normal cache-control writes into Trusted Foundations cache-maintenance SMCs, choosing reenable behavior after LP2.

## Dependencies
- ARM firmware ops from `<asm/firmware.h>`, secure monitor instruction support, and ARM register calling conventions.
- Device-tree helpers for discovery and required version properties.
- Optional L2X0/outer-cache support through `CONFIG_CACHE_L2X0`, `l2x0_saved_regs`, and `outer_cache`.
- Public Trusted Foundations platform definitions from `<linux/firmware/trusted_foundations.h>`.

## Integration Points
- Platform initialization calls `of_register_trusted_foundations()` to make these firmware ops available.
- CPU power-management and secondary CPU boot code use `firmware_ops` once registered.
- L2X0 code delegates secure cache-control writes through `outer_cache.write_sec`.

## Risks
- Missing `tlm,version-major` or `tlm,version-minor` properties trigger `panic()`, so bindings must be complete on matching systems.
- The SMC wrapper is ARM-specific inline assembly and assumes Trusted Foundations-compatible calling conventions.
- `cpu_boot_addr` and `tf_idle_mode` are global state, so concurrent or unexpected PM flows could change the arguments used by later SMCs.
- Version values are read but not used, which is safe only while all supported firmware revisions keep these SMCs compatible.

## Test/Build Signals
- Build coverage depends on ARM firmware support and optionally `CONFIG_CACHE_L2X0`.
- Runtime signal is `trusted_foundations_registered()` returning true after a matching DT node is processed.
- Platform PM testing should verify CPU boot address setup, entry into each supported idle mode, and L2X0 enable/disable behavior on hardware that requires secure cache maintenance.
