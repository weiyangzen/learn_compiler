# Research: sources/linux/drivers/usb/typec/mux/wcd939x-usbss.c

## Purpose
This file implements the Qualcomm WCD939x USBSS I2C driver, exposing a Type-C orientation switch and mode mux for a codec-side USB/DisplayPort/audio-accessory switch fabric. It programs WCD USBSS registers through regmap to route D+/D-, SBU/DP AUX, microphone, sense, and ground paths for USB, DisplayPort alternate mode, safe state, and analog audio accessory operation.

## Important APIs/Data Structures
- `struct wcd939x_usbss` stores the I2C client, reset GPIO, optional VDD regulator, regmap, Type-C switch/mux registrations, downstream codec switch/mux handles, current orientation, mode, and SVID.
- `wcd939x_usbss_set()` is the central register-programming routine. It derives `enable_usb`, `enable_dp`, and `enable_audio` from `mode`, `svid`, and orientation, then writes the USBSS switch select/enable registers.
- `wcd939x_usbss_switch_set()` implements `typec_switch_desc.set` and forwards the completed orientation update to the codec orientation switch.
- `wcd939x_usbss_mux_set()` implements `typec_mux_desc.set`, updates modal state and SVID, reprograms the hardware, and forwards the event to the codec mux.
- `wcd939x_usbss_probe()` initializes reset/regulator/regmap state, obtains downstream `fwnode_typec_mux_get()` and `fwnode_typec_switch_get()` references, and registers the local Type-C switch and mux.

## Control Flow
Probe allocates `struct wcd939x_usbss`, initializes the I2C regmap with range-window support, obtains reset/VDD resources, gets codec Type-C mux/switch handles, powers and resets the chip, applies baseline register configuration, sets safe mode, then registers the local switch and mux. Runtime Type-C events enter through either `wcd939x_usbss_switch_set()` or `wcd939x_usbss_mux_set()`, both serialized by `usbss->lock`, and call `wcd939x_usbss_set()` only when state changed. Removal unregisters local Type-C objects, disables the regulator, and releases downstream codec handles.

## Dependencies
The driver depends on I2C, regmap, GPIO descriptors, regulators, `linux/usb/typec_mux.h`, and DisplayPort Type-C state definitions from `linux/usb/typec_dp.h`. It also depends on firmware graph/connection descriptions that let it find a codec mux and orientation switch from the same fwnode.

## Integration Points
It integrates with the Type-C class as both a `typec_switch_dev` and `typec_mux_dev`. It chains operations to a codec-owned Type-C switch/mux after programming WCD939x routing, making it an intermediate hardware element in a connector signal path. Device matching uses I2C ID `wcd9390-usbss` and OF compatible `qcom,wcd9390-usbss`.

## Risks
The file as present contains apparent source defects: an extra `};` after the regmap config and a duplicated `struct wcd939x_usbss *usbss = typec_mux_get_drvdata(mux);` declaration in `wcd939x_usbss_mux_set()`. Either would break compilation. Runtime risks include partial register programming when an intermediate regmap write fails, reliance on fixed sleep windows for SBU/audio switch settling, and mandatory downstream codec mux/switch availability. `devm_regulator_get_optional()` returns `-ENODEV` when absent, but the code treats any error as fatal, so board descriptions must provide a usable `vdd` supply or an intentionally stubbed regulator.

## Test/Build Signals
Build coverage should at least compile the driver with Type-C mux support enabled and should catch the duplicated declaration/stray brace issues. Runtime signals include successful probe logs, visible Type-C mux/switch registration, correct forwarding to the codec path, and absence of regmap errors while switching between safe, USB2/USB3, DP-only, DP+USB, and audio modes.
