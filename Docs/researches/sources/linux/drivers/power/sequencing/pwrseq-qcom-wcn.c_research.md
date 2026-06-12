# Research: sources/linux/drivers/power/sequencing/pwrseq-qcom-wcn.c

## Purpose
Implements a Qualcomm WCN-family PMU power sequencing provider for Bluetooth and WLAN targets across WCN3990, QCA6390, WCN6750, WCN6855, and WCN7850-style devices.

## Important APIs/Data Structures
Key structures are `struct pwrseq_qcom_wcn_pdata` and `struct pwrseq_qcom_wcn_ctx`. Unit data covers VDDIO, bulk regulators, reference clock, XO clock assertion, Bluetooth GPIO enable, and WLAN GPIO enable. Target data exposes `bluetooth` and `wlan` targets with variant-specific dependencies and post-enable delays. Main functions include regulator/clock/GPIO enable-disable callbacks, `pwrseq_qcom_wcn_match_regulator`, `pwrseq_qcom_wcn3990_match`, and `pwrseq_qcom_wcn_probe`.

## Control Flow
Probe selects match data by compatible, allocates regulator bulk entries for the variant supply list, optionally gets separate VDDIO, optional BT/WLAN/XO GPIOs, preserves the current WLAN GPIO state while making it output, gets an optional reference clock, and registers the pwrseq provider. Matching checks whether a consumer's supply phandle points back to this PMU node, with special WCN3990 handling for Bluetooth and WiFi supply names. Power-on enables shared dependencies, asserts target GPIOs with inter-GPIO delay enforcement, runs variant power-up delays, and for WCN6855 toggles XO clock GPIO around post-enable.

## Dependencies
Depends on OF, regulator bulk/consumer APIs, GPIO descriptors, optional clocks, jiffies/delay helpers, pwrseq provider APIs, and platform driver matching.

## Integration Points
Selected by `POWER_SEQUENCING_QCOM_WCN`; it supplies `bluetooth` and `wlan` targets to QCOM wireless consumers and shares regulator/clock dependencies between them through the pwrseq core's unit reference counts.

## Risks
Supply-name matching is binding-sensitive; wrong consumer phandles prevent pwrseq lookup. The WLAN GPIO starts as `GPIOD_ASIS` to avoid dropping an active PCIe link, so initial hardware state matters. Variant delays and GPIO ordering are hardware requirements and regressions can cause non-enumeration or unstable radio startup.

## Test/Build Signals
Build with OF or compile-test and the pwrseq core. Runtime tests should cover every compatible's supply list, Bluetooth and WLAN independent/shared enable counts, GPIO delay enforcement, WCN3990 special matching, WCN6855 XO GPIO sequence, optional clock absence, and regulator/GPIO error paths.
