# Research: sources/linux/include/soc/tegra/tegra-cbb.h

## Purpose

This header defines the common interface for Tegra Central Backbone (CBB) error-reporting drivers. It abstracts CBB instances, operations, interrupt lookup, registration, error formatting, and common enable/clear/status helpers.

## Important APIs/data structures

- `struct tegra_cbb_error`: decoded error metadata with code, source, and description strings.
- `struct tegra_cbb`: registered CBB instance containing a device pointer, operation table, and list node.
- `struct tegra_cbb_ops`: SoC-specific callbacks for debugfs output, interrupt enable, error/fault/stall enable, error clear, and status read.
- Public helpers: `tegra_cbb_get_irq()`, `tegra_cbb_print_err()`, `tegra_cbb_print_cache()`, `tegra_cbb_print_prot()`, `tegra_cbb_register()`, `tegra_cbb_fault_enable()`, `tegra_cbb_stall_enable()`, `tegra_cbb_error_clear()`, and `tegra_cbb_get_status()`.

## Control flow

A SoC-specific CBB driver fills a `struct tegra_cbb` with device and callbacks, obtains non-secure and secure IRQs with `tegra_cbb_get_irq()`, registers the instance, and enables interrupts/errors/faults/stalls through common wrappers. When a fault occurs or debugfs is read, the driver uses common print helpers plus its decode tables to present cache, protection, status, source, and description data.

## Dependencies

The header includes Linux list handling and references `struct device`, `struct platform_device`, `struct seq_file`, and `u32` through surrounding kernel declarations. The `tegra_cbb_print_err()` helper uses a `__printf` format annotation.

## Integration points

It is shared by Tegra CBB common code and SoC-specific implementations such as Tegra194/Tegra234 CBB drivers. It integrates with platform IRQ resources, debugfs/seq_file diagnostics, and hardware fault interrupt handling.

## Risks

The operation table is partially optional by design, so wrappers must tolerate absent callbacks or drivers must provide every required operation. Error decoding depends on SoC-specific bitfields and tables; a wrong decode can mislead fault triage. Secure and non-secure IRQ resources may differ by platform, so IRQ lookup must handle both correctly.

## Test/build signals

Build signals include Tegra CBB common and SoC-specific drivers with debugfs enabled and disabled. Runtime signals include successful CBB registration, IRQ enablement, readable debugfs output, decoded injected bus faults, correct cache/protection field formatting, and status clear behavior after faults.
