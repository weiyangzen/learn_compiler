# Research: sources/linux/include/dt-bindings/pinctrl/pinctrl-sg2002.h

## Purpose

This generated binding header lists Sophgo SG2002 pin identifiers for device-tree pinctrl use. It provides symbolic names for audio, SD0/SD1, UART, eMMC, JTAG, I2C, power, Ethernet, USB, MIPI RX/TX, ADC, GPIO calibration, and related pins.

## Important APIs/Data Structures

- `PIN_<name>` macros map SG2002 signal names to numeric pin IDs.
- The numbering is sparse and sequential-looking but contains gaps that reflect vendor pinout data.
- The header includes `pinctrl-cv18xx.h`, making shared `PINMUX()` and `PINMUX2()` available.
- `_DT_BINDINGS_PINCTRL_SG2002_H` is the include guard.

## Control Flow

There is no executable logic. Device-tree preprocessing substitutes pin IDs and packs them with mux values through shared CV18xx helpers. The SG2002 pinctrl driver consumes the resulting cells at runtime.

## Dependencies

- Direct include dependency on `dt-bindings/pinctrl/pinctrl-cv18xx.h`.
- Depends on SG2002 driver data matching the vendor-derived numeric pin IDs.
- Depends on DTS files using the correct SoC-specific header rather than a similar CV1800B or SG2000 header.

## Integration Points

- Integrated by SG2002 board device trees in pinctrl groups.
- Shares the CV18xx-family pinmux encoding with other Sophgo low-power SoCs.
- Provides symbolic coverage for common embedded interfaces: SD/eMMC boot/storage, UART console, I2C, Ethernet, USB detect, and MIPI lanes.

## Risks

- Sparse numeric IDs are easy to mis-copy and difficult to validate without vendor data.
- Some names overlap with CV1800B/SG2000 but have different numeric IDs, so cross-SoC substitution is unsafe.
- ABI stability is important because DTS files may be compiled independently of the kernel tree.
- Incorrect pin ID constants can compile cleanly and fail only when hardware pins do not respond.

## Test/Build Signals

- SG2002 DTB compilation catches undefined macro and include issues.
- Binding schema checks can catch property format problems but usually not wrong numeric pin identity.
- Board bring-up should validate storage, serial console, networking, USB detect, MIPI, and power/reset pin behavior.
