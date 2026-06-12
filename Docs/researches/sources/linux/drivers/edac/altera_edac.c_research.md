# Research: sources/linux/drivers/edac/altera_edac.c

## Purpose

This file is the main EDAC implementation for Altera/Intel SoCFPGA platforms. It combines three major roles in one translation unit:

- SDRAM EDAC memory-controller support,
- generic EDAC-device support for discrete ECC-protected blocks such as OCRAM and L2,
- Arria10/Stratix10 ECC-manager support with shared IRQ routing, platform-specific initialization, and error injection/debugfs plumbing.

## Important APIs/Data Structures

- Table-driven configuration:
- `c5_data` and `a10_data` provide SDRAM register layout descriptions.
- Many `static const struct edac_device_prv_data ...` instances describe per-peripheral setup, IRQ clearing, injection, and panic behavior.
- Runtime structs from `altera_edac.h`:
- `struct altr_sdram_mc_data`
- `struct altr_edac_device_dev`
- `struct altr_arria10_edac`
- Key EDAC APIs:
- `edac_mc_alloc()` / `edac_mc_add_mc()` for SDRAM.
- `edac_device_alloc_ctl_info()` / `edac_device_add_device()` for device-style ECC blocks.
- `edac_mc_handle_error()`, `edac_device_handle_ce()`, `edac_device_handle_ue()`.
- Platform infrastructure:
- OF match tables and `of_platform_populate()`
- syscon/regmap access
- irq domains and chained IRQ handlers for Arria10/Stratix10
- panic notifier for Stratix10 DBE reporting
- debugfs injection hooks guarded by `CONFIG_EDAC_DEBUG`

## Control Flow

- SDRAM path:
- `altr_sdram_probe()` looks up the SDRAM syscon regmap, validates ECC enablement, derives total RAM from DT memory nodes, clears counters, allocates an EDAC MC instance, requests IRQs, and enables controller interrupts.
- `altr_sdram_mc_err_handler()` distinguishes CE versus UE from controller status. UEs panic immediately; CEs are reported through EDAC and the IRQ is cleared.
- Generic parent path:
- `altr_edac_probe()` is a simple OF-population parent that instantiates child EDAC devices for older SoCFPGA layouts.
- Generic EDAC-device path:
- `altr_edac_device_probe()` maps a child ECC block, selects behavior from OF match data, runs optional dependency/setup logic, requests CE/UE IRQs, registers an EDAC device, and optionally creates debugfs injection files.
- `altr_edac_device_handler()` clears status, reports CE/UE, and panics on UE for the generic handler.
- Arria10/Stratix10 manager path:
- `altr_edac_a10_probe()` allocates `struct altr_arria10_edac`, gets the sysmgr regmap, creates a 64-entry irq domain, installs chained handlers for shared SB/DB interrupt sources, optionally registers a panic notifier on 64-bit S10 systems, and iterates child nodes to add specific EDAC devices.
- `altr_edac_a10_irq_handler()` reads the ECC-manager status register and dispatches set bits into the irq domain so per-device handlers run.
- Device-specific setup paths initialize ECC blocks, validate parent availability, optionally initialize memory contents for ECC, or create extra logical devices such as SDMMC Port B.
- Debug/injection path:
- SDRAM, generic device, and Arria10 device variants each expose different debugfs write handlers under `CONFIG_EDAC_DEBUG`.
- Several injection paths either toggle interrupt-test bits directly or perform read/modify/write cycles against dedicated ECC block access registers.

## Dependencies

- Build-time dependencies come from many sub-options in `Kconfig`: `EDAC_ALTERA`, plus `EDAC_ALTERA_SDRAM`, `L2C`, `OCRAM`, `ETHERNET`, `NAND`, `DMA`, `USB`, `QSPI`, `SDMMC`.
- Runtime dependencies are substantial:
- firmware/bootloader must often initialize memory before Linux,
- DT nodes, parent relationships, and interrupt descriptions must be correct,
- sysmgr syscon/regmap access must be available,
- some S10 paths rely on Intel SMC calls for ECC state and fatal DBE handling.

## Integration Points

- Integrates with EDAC core through both memory-controller and device frameworks.
- Integrates with OF extensively:
- SDRAM controller nodes,
- ECC manager parent nodes,
- per-peripheral ECC child nodes,
- CPU/board compatibility checks such as `of_machine_is_compatible("altr,socfpga-arria10")`.
- Integrates with Linux IRQ infrastructure through direct IRQ handlers, chained IRQ handlers, and an irq domain.
- Integrates with platform firmware on S10 through ARM SMC calls and sticky sysmgr registers to preserve fatal-error context across reboot.

## Risks

- This is a high-complexity file covering multiple SoC generations and both MC/device EDAC models. Regression risk is high when changing shared helpers.
- Many runtime assumptions are external: boot firmware must initialize memory/ECC correctly, parent DT nodes must be enabled, and some errors intentionally panic the kernel.
- UE policy is intentionally aggressive in several paths. That protects data integrity but makes misconfiguration costly.
- The Arria10/Stratix10 shared-IRQ model is subtle. Bugs in irq-domain setup or status-bit mapping can misroute errors between devices.
- Suspend is explicitly blocked for the SDRAM path, signaling incomplete power-management support when EDAC is active.

## Test/Build Signals

- Multiple `module_platform_driver()` registrations show that one source file emits several platform drivers depending on config.
- `MODULE_DEVICE_TABLE(of, ...)` entries cover SDRAM controllers, parent ECC managers, generic ECC devices, and Arria10/Stratix10 managers.
- Debug-only injection support is present throughout, which is the main built-in test signal in this codebase.
- No standalone selftests are embedded here. Bring-up confidence comes from successful DT matching, IRQ registration, and the platform-specific injection hooks.
