# Research: sources/linux/drivers/soc/qcom/qcom_gsbi.c

## Purpose
`qcom_gsbi.c` configures Qualcomm GSBI blocks, which multiplex serial protocols such as SPI, UART, and I2C on older SoCs. It programs the GSBI control register with the protocol mode and optional CRCI value, updates TCSR ADM CRCI routing when available, enables the interface clock, and populates child devices below the GSBI node.

## Important APIs/Data Structures
`struct gsbi_info` stores the enabled interface clock, selected protocol mode, CRCI value, and optional TCSR regmap. `struct crci_config` points at SoC-specific CRCI bitmask tables; the file defines tables for IPQ8064, APQ8064, MSM8960, and MSM8660. `tcsr_dt_match` maps TCSR compatible strings to those tables.

The only driver callback is `gsbi_probe()`. It reads `cell-index`, `qcom,mode`, and optional `qcom,crci`, uses `syscon_regmap_lookup_by_phandle()` for `"syscon-tcsr"`, and finally calls `of_platform_populate()` to instantiate child serial controllers.

## Control Flow
Probe allocates state, maps the GSBI register resource, and looks up the optional TCSR syscon. If TCSR is present, it parses the referenced node and selects a CRCI config table. It validates `cell-index` as 1 through `MAX_GSBI`, reads the protocol mode, enables the `"iface"` clock, writes `(mode << GSBI_PROTOCOL_SHIFT) | crci` to `GSBI_CTRL_REG`, and updates each TCSR CRCI row for this GSBI instance. SPI clears the selected CRCI bits; other modes set them. A write memory barrier follows to keep the control write ordered before child devices are populated.

## Dependencies
The driver uses platform-device probing, OF parsing/population, MMIO, clocks, syscon/regmap, and `dt-bindings/soc/qcom,gsbi.h` for protocol constants. It does not call helpers from the other listed files directly.

## Integration Points
Integration is device-tree driven. The GSBI node supplies `cell-index`, `qcom,mode`, optional `qcom,crci`, and optionally a `"syscon-tcsr"` phandle. Children under the GSBI node depend on this parent completing protocol and clock setup before they bind. The TCSR syscon integration makes the driver responsible for routing ADM CRCI lines consistently with the selected serial protocol.

## Risks
Invalid or missing `cell-index` and `qcom,mode` fail probe. TCSR lookup is optional, so boards without a matching syscon still program the GSBI mode but may lack CRCI mux updates. The CRCI tables are indexed by `gsbi_num - 1`; the validation against `MAX_GSBI` protects the access. There is no remove callback to undo protocol/TCSR configuration, which is acceptable for static SoC mux setup but means hot-unbind does not restore defaults.

## Test/Build Signals
The file registers through `module_platform_driver(gsbi_driver)` and has an OF table for `"qcom,gsbi-v1.0.0"`. Build coverage needs clock, regmap/syscon, OF platform, and GSBI binding constants. Runtime signals are probe logs showing selected protocol/CRCI, the interface clock enabling successfully, child devices appearing under the GSBI node, and correct TCSR updates when a matching syscon is present.
