# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_i2c_regs.h

## Purpose
This header defines SoC-relative I2C bridge/configuration register offsets and access registers used by Xe display/SoC-side I2C plumbing.

## Important APIs/Data Structures
Key macros are `I2C_BRIDGE_OFFSET`, `I2C_CONFIG_SPACE_OFFSET`, `I2C_MEM_SPACE_OFFSET`, remap registers `REG_SG_REMAP_ADDR_PREFIX` and `REG_SG_REMAP_ADDR_POSTFIX`, `I2C_BRIDGE_PCICFGCTL`, `I2C_CONFIG_CMD`, and `I2C_CONFIG_PMCSR`. `ACPI_INTR_EN` is the bridge interrupt-enable bit.

## Control Flow
There are no functions. Callers use the constants to program remapping and PCI-config-like control/status registers for the I2C bridge.

## Dependencies
It includes `<linux/pci_regs.h>` for `PCI_COMMAND`, `xe_reg_defs.h` for typed registers/bit helpers, and `xe_regs.h` for `SOC_BASE`.

## Integration Points
The file integrates with SoC register access code and any I2C bridge initialization or interrupt configuration path that needs the shared graphics/SoC base offsets.

## Risks
All offsets are based on `SOC_BASE`; using these on platforms with a different SoC register map would access unrelated registers. `I2C_CONFIG_PMCSR` uses a fixed config-space offset and depends on the target bridge matching that layout.

## Test/Build Signals
Build success validates include availability. Runtime signals are successful I2C bridge initialization, ACPI interrupt enablement, and absence of remap/config-space access faults.
