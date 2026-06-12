# Research: sources/linux/arch/powerpc/platforms/powernv/setup.c

## Purpose
This is the main PowerNV machine-description file. It wires the platform into `define_machine(powernv)`, interprets OPAL firmware feature flags, configures security mitigations, selects interrupt infrastructure, and implements restart, poweroff, shutdown, and kexec-specific paths.

## Important APIs/Data Structures
- `fw_feature_is()` and `init_fw_feat_flags()` translate OPAL device-tree firmware flags into `security_ftr_*` state.
- `pnv_setup_arch()` performs platform setup after probe.
- `pnv_restart()`, `pnv_power_off()`, and `pnv_shutdown()` implement machine lifecycle hooks.
- `pnv_kexec_cpu_down()` handles CPU teardown for kexec.
- `define_machine(powernv)` publishes the machine descriptor and callbacks.

## Control Flow
`pnv_probe()` is the platform detection entry point. If OPAL is available it installs OPAL-backed machine hooks through `pnv_setup_machdep_opal()`, then calls `pnv_init()` for early LPC, console, and MCE SLB-buffer setup.

Later, `pnv_setup_arch()` sets the panic timeout, programs security mitigations from `/ibm,opal/fw-features`, initializes SMP, NVRAM support, NAP idle, guarded-core warnings, and RNG setup. `pnv_init_IRQ()` prefers native XIVE and falls back to XICS. `pnv_show_cpuinfo()` reports model, firmware type, and MMU mode.

Shutdown flows share `pnv_prepare_going_down()`, which disables OPAL events, prints pending flash-update notices, stops secondary CPUs, and hard-disables interrupts. Restart and poweroff then loop on OPAL reboot or power-down calls, polling or delaying on busy responses. The kexec path tears down interrupt controllers, returns secondary CPUs to OPAL when available, and reinitializes endianness and MMU capabilities before the next kernel.

## Dependencies
- OPAL firmware entry points and feature tokens.
- XIVE/XICS interrupt backends.
- PowerPC mitigation helpers such as `setup_rfi_flush()`, `setup_count_cache_flush()`, and `setup_stf_barrier()`.
- CPU feature and PVR checks for generation-specific behavior.

## Integration Points
- Owns many `ppc_md` callbacks through `define_machine(powernv)`.
- Calls into PowerNV submodules: `pnv_smp_init()`, `pnv_rng_init()`, `pnv_pci_init()`, and `pnv_pci_shutdown()`.
- Interfaces with OPAL firmware for boot time, machine check, HMI, reboot, and shutdown handling.

## Risks
- Firmware-flag interpretation directly affects security mitigation state, so stale or missing OPAL properties can change behavior materially.
- Restart and poweroff paths intentionally spin forever after issuing terminal OPAL calls.
- Several features are conditional on MMU mode, CPU generation, or OPAL token availability, which makes platform behavior highly configuration-dependent.

## Test/Build Signals
- Compiled into the PowerNV machine definition and selected only when the machine `compatible` string is `ibm,powernv`.
- Behavior changes with `CONFIG_KEXEC_CORE`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_PPC_TRANSACTIONAL_MEM`, and hash-vs-radix MMU configuration.
- Successful IRQ setup is guarded by `WARN_ON(!ppc_md.get_irq)` after XIVE/XICS init.
