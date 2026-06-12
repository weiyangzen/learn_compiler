# Research: sources/linux/drivers/net/wireless/ath/ath10k/ahb.h

## Purpose
This header defines ath10k AHB platform-private state, QCA4019 register ranges and reset/halt constants, and init/exit declarations or stubs for the AHB platform driver.

## Important APIs/Data Structures
- `struct ath10k_ahb` stores the platform device, mapped WLAN/GCC/TCSR memory, memory length, IRQ, clocks, and reset controls.
- `ATH10K_GCC_REG_BASE/SIZE` and `ATH10K_TCSR_REG_BASE/SIZE` define auxiliary register windows.
- Register offsets cover FEPLL divider, scratch register, WLAN core ID, WiFi global config, WCSS halt request/ack registers, and CPU interrupt mask.
- `ath10k_ahb_init()` and `ath10k_ahb_exit()` register/unregister AHB support when `CONFIG_ATH10K_AHB` is enabled, otherwise they are inline no-op stubs.

## Control Flow
There is no executable flow in the enabled declarations beyond the disabled-config stubs. `ahb.c` uses the constants during platform probe, reset, clock, halt, and CPU wake sequences.

## Dependencies
- Linux platform device API.
- Enabled declarations depend on `CONFIG_ATH10K_AHB`.
- The structure fields depend on clock and reset-control APIs used by `ahb.c`.

## Integration Points
- Included by `ahb.c` and by ath10k initialization code that calls `ath10k_ahb_init()` and `ath10k_ahb_exit()`.
- AHB private state is embedded after PCI private state and accessed through `ath10k_pci_priv(ar)->ahb[0]`.
- Register constants are specific to the QCA4019 AHB/IPQ platform path.

## Risks
- Hard-coded physical register bases and offsets are SoC-specific.
- Disabled-config stubs return success, so callers must not assume AHB support is active unless configuration selected it.
- Reset and halt constants define low-level platform sequencing; incorrect values can leave the WLAN core or AXI bus hung.

## Test/Build Signals
- Build with and without `CONFIG_ATH10K_AHB` to validate real declarations and no-op stubs.
- Runtime signals include successful platform resource mapping, clock/reset acquisition, AXI halt acknowledgments, and platform driver registration.
