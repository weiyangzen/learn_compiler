# Research: sources/linux/drivers/phy/apple/atc.c

## Purpose
This driver implements the Apple Type-C PHY found in Apple Silicon SoCs. It coordinates USB2, USB3, USB4/Thunderbolt, and DisplayPort lane muxing, applies firmware-provided tunables, exposes multiple generic PHYs, provides a DWC3 reset controller, and registers Type-C switch/mux callbacks.

## Important APIs/Data Structures
`struct apple_atcphy` is the central state object: it stores mapped register blocks, tunables, current mode, lane orientation, DP link rate, pipehandler state, three PHY handles, reset-controller state, Type-C switch/mux handles, and a mutex. `enum atcphy_mode` models OFF, USB2, USB3, USB3+DP, TBT, USB4, and DP. `atcphy_modes[]` maps each mode to crossbar, lane modes, DP-lane use, swap behavior, DP AUX enablement, and pipehandler target state. `dp_lr_config[]` maps DP link rates to AUSPLL and lane settings.

## Control Flow
Probe allocates state, maps five named resources (`core`, `lpdptx`, `axi2af`, `usb2phy`, `pipehandler`), parses Apple tunables, initializes OFF state, then finalizes by asserting DWC3 reset, powering down USB2 and ATC PHY state, putting the pipehandler in dummy mode, and registering reset, mux, switch, and three PHY providers. Type-C orientation changes only update `swap_lanes`. Type-C mux changes translate safe/USB/USB4/TBT/DP states into `atcphy_configure()`, which powers on/off the PHY, applies tunables, enables DP AUX when needed, enables clocks, configures lanes/crossbar, and releases PHY reset. USB3 `.set_mode` configures the pipehandler for host/device after the mux selected a mode. DP `.configure` maps link rate requests to AUSPLL and per-lane programming.

## Dependencies
The driver depends on generic PHY, reset controller, Type-C switch/mux/altmode APIs, USB PD definitions, Apple tunable parsing, MMIO resource mapping, mutexes, and polling helpers.

## Integration Points
The compatible string is `apple,t8103-atcphy`. Generic PHY xlate returns USB2, USB3, or DP PHY by `PHY_TYPE_*`. The reset controller is consumed by the attached DWC3 controller. Type-C framework callbacks drive orientation and protocol mode selection. Tunables named in DT provide the high-speed calibration values needed beyond USB2-only operation.

## Risks
Much of the register sequence is reverse engineered and timing-sensitive. USB4 pipehandler mode is explicitly not implemented and falls back to dummy/USB2 behavior. State is shared across PHY, reset, switch, and mux callbacks, so locking is critical. Missing or invalid tunables fail probe; incorrect tunables can produce bad high-speed lane behavior. DP rate programming rejects voltage/lane-setting requests and supports only known link rates.

## Test/Build Signals
Build requires `CONFIG_PHY_APPLE_ATC`, Type-C APIs, and `APPLE_TUNABLE`. Runtime signals include successful mapping of all named resources, tunable parsing, Type-C mux transitions, DWC3 reset behavior, USB2/USB3 enumeration, DP AUX/link-rate programming, and warnings from pipehandler/AUSPLL polling paths.
