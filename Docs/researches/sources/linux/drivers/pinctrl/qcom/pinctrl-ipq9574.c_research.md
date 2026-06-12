# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-ipq9574.c

## Purpose

This file defines the Qualcomm IPQ9574 TLMM pin controller data for the shared MSM pinctrl driver. It enumerates GPIO pins 0-64, function/group mappings, standard TLMM register fields, and a reserved-GPIO list for pads that should not be exposed as normal GPIOs.

## Important APIs/Data Structures

- `PINGROUP(id, ...)` builds `struct msm_pingroup` entries with the newer IPQ-style 0x1000 register stride and fixed mux/pull/drive/OE/IO/interrupt bit positions.
- `ipq9574_pins[]` declares 65 GPIO descriptors.
- `enum ipq9574_functions`, group arrays, and `ipq9574_functions[]` expose functions including SDC, QSPI, BLSP serial, PCIe clock/wake, PTA/WCI/CXC, QDSS A/B trace and CTI triggers, audio, MDIO/MDC, PWM, TRNG/PRNG, GCC test, TSENS, and WLAN/radio-related signals.
- `ipq9574_groups[]` maps each GPIO group to GPIO mode and up to nine alternate muxes.
- `ipq9574_reserved_gpios[]` marks GPIOs 34-37 and 59 as reserved, ending with `-1`.
- `ipq9574_pinctrl` packages the SoC data, including `.reserved_gpios = ipq9574_reserved_gpios` and `.ngpios = 65`.

## Control Flow

`ipq9574_pinctrl_init()` registers the platform driver via `arch_initcall()`. A device-tree node with `compatible = "qcom,ipq9574-tlmm"` binds to `ipq9574_pinctrl_probe()`, which calls `msm_pinctrl_probe(pdev, &ipq9574_pinctrl)`. `ipq9574_pinctrl_exit()` unregisters the driver. Runtime pin operations are delegated to the common MSM pinctrl code.

## Dependencies

The file uses Linux module, OF, and platform-device APIs and the Qualcomm shared `pinctrl-msm.h` interface. It depends on the common driver honoring `.reserved_gpios` and interpreting the group register metadata for pinmux, pinconf, GPIO, and IRQ handling. `MODULE_DEVICE_TABLE()` exports the `qcom,ipq9574-tlmm` match for module aliasing.

## Integration Points

External integration is through the `qcom,ipq9574-tlmm` compatible string and through device-tree pinctrl states that reference `gpio0`-`gpio64` groups and IPQ9574 function names. The file connects TLMM pads to SDC/QSPI storage, BLSP serial buses, PCIe, Ethernet MDIO/MDC, audio, QDSS debug, PWM, test clocks, and coexistence/radio control signals. Reserved GPIOs integrate with the shared driver to prevent unsafe use of protected pads.

## Risks

The reserved GPIO list is a key behavioral difference from nearby IPQ drivers; losing or mis-editing it could expose pins that firmware or hardware expects to remain unavailable. Mux slot ordering must match hardware, especially for dense QDSS, PCIe, and audio groups. Some pads have multiple similarly named debug functions, so group-list typos can be hard to spot. Interrupt handling assumes the same target-bit layout and target value 3 for all non-reserved GPIOs.

## Test/Build Signals

Build should confirm all function names resolve, the reserved GPIO list is typed correctly, and the OF table is emitted. Runtime checks should confirm probe on `qcom,ipq9574-tlmm`, registration of 65 GPIO descriptors with GPIOs 34-37 and 59 reserved, successful pinctrl state application for storage/PCIe/BLSP/MDIO/QDSS/audio groups, and working GPIO interrupts on exposed pads.
