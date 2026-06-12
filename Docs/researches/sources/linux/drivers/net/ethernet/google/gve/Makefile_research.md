# Research: sources/linux/drivers/net/ethernet/google/gve/Makefile

## Purpose
`google/gve/Makefile` defines the object composition for the Google Virtual Ethernet driver. It builds the main `gve.o` module or built-in object from control path, data path, ethtool, admin queue, utility, flow steering, and DQO buffer-management sources.

## Important APIs/Data Structures
- `obj-$(CONFIG_GVE) += gve.o` emits the driver object when enabled.
- `gve-y` lists core objects: `gve_main.o`, GQI/DQO Tx and Rx, `gve_ethtool.o`, `gve_adminq.o`, `gve_utils.o`, `gve_flow_rule.o`, and `gve_buffer_mgmt_dqo.o`.
- `gve-$(CONFIG_PTP_1588_CLOCK) += gve_ptp.o` conditionally adds PTP support.

## Control Flow
Kbuild combines all `gve-y` objects into `gve.o`. If PTP clock support is enabled, `gve_ptp.o` is included; otherwise PTP declarations in `gve.h` resolve to stubs.

## Dependencies
- `CONFIG_GVE` from Kconfig.
- `CONFIG_PTP_1588_CLOCK` for optional timestamp/clock support.
- Source files listed here must provide the symbols declared in `gve.h` and `gve_adminq.h`.

## Integration Points
- `google/Makefile` delegates into this directory.
- `gve_adminq.o` implements admin command functions declared by `gve_adminq.h`.
- Optional `gve_ptp.o` implements PTP functions declared conditionally by `gve.h`.

## Risks
- Missing an object from `gve-y` causes link errors for symbols declared in headers.
- Adding a new source file without updating this makefile will leave functionality unbuilt.
- PTP-dependent references must remain behind `CONFIG_PTP_1588_CLOCK` or use stubs.

## Test/Build Signals
- Module build should produce one `gve.ko` when `CONFIG_GVE=m`.
- Builds with and without `CONFIG_PTP_1588_CLOCK` should link cleanly.
- `nm` or modpost output should show no unresolved `gve_*` symbols.
