# Research: sources/linux/include/linux/platform_data/ti-sysc.h

## Purpose
Defines TI sysc interconnect target module platform data, quirks, register offsets, and idle/reset flags used by the sysc driver.

## Important APIs and Data Structures
- Data structures: `struct ti_sysc_cookie`, `struct sysc_regbits`, `struct sysc_capabilities`, `struct sysc_config`, `struct ti_sysc_module_data`, `struct ti_sysc_platform_data`.
- Enums: `enum ti_sysc_module_type`, `enum sysc_registers`.
- Macros/constants: `SYSC_MODULE_QUIRK_OTG`, `SYSC_QUIRK_RESET_ON_CTX_LOST`, `SYSC_QUIRK_REINIT_ON_CTX_LOST`, `SYSC_QUIRK_REINIT_ON_RESUME`, `SYSC_QUIRK_GPMC_DEBUG`, `SYSC_MODULE_QUIRK_ENA_RESETDONE`, `SYSC_MODULE_QUIRK_PRUSS`, `SYSC_MODULE_QUIRK_DSS_RESET`, `SYSC_MODULE_QUIRK_RTC_UNLOCK`, `SYSC_QUIRK_CLKDM_NOAUTO`, `SYSC_QUIRK_FORCE_MSTANDBY`, `SYSC_MODULE_QUIRK_AESS`, `SYSC_MODULE_QUIRK_SGX`, `SYSC_MODULE_QUIRK_HDQ1W`. These are primarily flag/quirk values used by callers and consumers.
- Callback hooks carried in data structures include `soc_type_gp()`, `init_clockdomain()`, `clkdm_deny_idle()`, `clkdm_allow_idle()`, `init_module()`, `enable_module()`, `idle_module()`, `shutdown_module()`.
- `struct ti_sysc_cookie` notable fields include `data`, `clkdm`; these are the fields most likely to define the driver contract.
- `struct sysc_regbits` notable fields include `midle_shift`, `clkact_shift`, `sidle_shift`, `enwkup_shift`, `srst_shift`, `autoidle_shift`, `dmadisable_shift`, `emufree_shift`; these are the fields most likely to define the driver contract.
- `struct sysc_capabilities` notable fields include `type`, `sysc_mask`, `regbits`, `mod_quirks`; these are the fields most likely to define the driver contract.
- `struct sysc_config` notable fields include `sysc_val`, `syss_mask`, `midlemodes`, `sidlemodes`, `srst_udelay`, `quirks`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/ti-sysc.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
