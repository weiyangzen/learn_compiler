# Research: sources/linux/drivers/net/ethernet/cavium/thunder/thunder_xcv.c

## Purpose
This file implements the Cavium Thunder XCV/RGX support block driver. It probes the XCV PCI function, maps its register BAR, exports hardware initialization and link setup helpers, and lets the BGX/RGX MAC driver configure XCV datapath resets, clock/DLL state, compensation, speed, packet flow, and credit return.

## Important APIs/Data Structures
- `struct xcv` stores the mapped register base and PCI device pointer.
- A singleton `xcv` pointer represents the one XCV block used by RGX paths.
- `xcv_init_hw` initializes DLL, clock tree, compensation controller, and port enable state.
- `xcv_setup_link` configures speed and packet/data reset bits for link up/down and returns credits to RGX.
- `xcv_driver` binds PCI vendor Cavium device `0xA056` and supplies probe/remove.
- Register constants define `XCV_RESET`, `XCV_DLL_CTL`, `XCV_COMP_CTL`, `XCV_CTL`, interrupt registers, in-band status, and batch credit return.

## Control Flow
Probe allocates the singleton state, stores it in PCI driver data, enables the PCI device, requests regions, maps the configuration BAR, and leaves hardware setup to callers. `xcv_init_hw` clears DLL and clock resets, waits for DLL lock, configures DLL bypass, enables compensation and waits for the state machine, enables the XCV port, and then sets the clock reset bit as required by the hardware sequence. `xcv_setup_link` maps link speed to a two-bit speed value, programs speed and RX/TX data and packet reset bits on link up, returns one batch credit to RGX, and clears packet-flow bits on link down. Remove frees the singleton, releases regions, and disables PCI.

## Dependencies
- Internal `nic.h` and `thunder_bgx.h` for shared PCI BAR and exported prototype context.
- Linux PCI, module, netdevice, PHY/OF/ACPI includes, and relaxed MMIO accessors.
- `thunder_bgx.c` calls `xcv_init_hw` for RGX probe and `xcv_setup_link` from RGX LMAC RX/TX and link-change paths.

## Integration Points
- Exported symbols are declared in `thunder_bgx.h` and consumed by BGX/RGX code.
- RGX link setup depends on XCV probe order; `xcv_setup_link` logs an error and returns if the singleton has not been initialized.
- XCV speed programming follows BGX LMAC link state and speed values passed by `bgx_lmac_rx_tx_enable` or SGMII link-change handling.

## Risks
- The singleton design does not support multiple XCV instances and has no locking around concurrent link setup calls.
- `xcv_init_hw` dereferences `xcv` without a local null check, so callers must only invoke it after successful probe.
- Probe uses managed allocation but also explicitly calls `devm_kfree` in remove/error paths; this is unusual and requires care if cleanup style changes.
- Link speed mapping defaults to the 1000M encoding for any speed other than 10 or 100.

## Test/Build Signals
- Build signals include successful compilation with `thunder_bgx.h` and export symbol resolution for BGX.
- Runtime signals include XCV PCI probe, BGX RGX probe calling `xcv_init_hw`, link-up/down transitions causing correct `XCV_CTL` and `XCV_RESET` changes, and no "XCV init not done" errors during RGX use.
