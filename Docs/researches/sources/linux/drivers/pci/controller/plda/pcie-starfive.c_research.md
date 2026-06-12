# Research: sources/linux/drivers/pci/controller/plda/pcie-starfive.c

## Purpose
This file implements the StarFive JH7110 PCIe host driver on top of the common PLDA host layer. It handles clocks, resets, PHY, regulator, PERST GPIO, syscon setup, root-port config quirks, link polling, and suspend/resume for the StarFive platform.

## Important APIs/data structures
- `struct starfive_jh7110_pcie` embeds `struct plda_pcie_rp` and stores StarFive resources such as clocks, reset controls, syscon regmap, regulator, GPIO, and PHY.
- `starfive_pcie_ops` uses `plda_pcie_map_bus()` with custom config read/write wrappers that hide root-complex BAR0/1.
- `sf_host_ops` provides platform `host_init()` and `host_deinit()` callbacks for `plda_pcie_host_init()`.
- `stf_pcie_event` identifies the common PLDA INTx and MSI event numbers.

## Control flow
`starfive_pcie_probe()` allocates state, parses device tree resources, enables runtime PM, fills PLDA host callbacks and event bitmap, then calls `plda_pcie_host_init()`. The platform host init enables PHY, selects root-port mode in syscon, configures clock request, enables clocks and resets, powers optional 3.3 V rail, asserts/deasserts PERST with required waits, disables extra physical functions, enables the PLDA root port, hides the RC BAR, sets bridge class code, disables LTR forwarding, enables 64-bit prefetch windows, and polls link status. Remove and noirq suspend/resume undo or restore PHY and clock state.

## Dependencies
- Depends on `pcie-plda.h` and `pcie-plda-host.c`.
- Requires OF properties for clocks, resets, `starfive,stg-syscon`, static PCI domain number, optional PHY, optional `perst` GPIO, and optional `vpcie3v3` regulator.
- Uses Linux PHY, regmap, reset, regulator, GPIO, runtime PM, and platform driver APIs.

## Integration points
- Registered as a platform driver matching `starfive,jh7110-pcie`.
- Uses the common PLDA host helper for host bridge allocation, IRQ domains, MSI, and ATR setup.
- The config read/write hooks hide root-port BAR0/1 because those BARs expose PLDA bridge internal registers that endpoints should not access through DMA.
- Domain number selects the syscon base for PCIe controller 0 or 1.

## Risks
- `starfive_pcie_host_init()` enables the regulator but only logs failure, so later setup may proceed after power enable failure.
- `starfive_pcie_disable_phy()` is called unconditionally by some teardown paths even though the PHY is optional.
- Runtime PM return from `pm_runtime_get_sync()` is not checked.
- Link-down is informational and does not fail probe, which may be intentional but can hide board integration problems.

## Test/build signals
- Build with the StarFive PLDA driver and common PLDA host support.
- Device-tree tests should cover valid domain numbers 0 and 1, optional regulator/PHY/GPIO combinations, and interrupt child node requirements from the common layer.
- Runtime signals include root bus enumeration, hidden root BAR reads returning zero, link-up or link-down log messages, MSI/INTx operation, and suspend/resume preserving controller access.
