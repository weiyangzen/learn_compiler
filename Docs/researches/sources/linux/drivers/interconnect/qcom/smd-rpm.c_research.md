# Research: sources/linux/drivers/interconnect/qcom/smd-rpm.c

## Purpose

`smd-rpm.c` is a small Qualcomm interconnect proxy for sending legacy RPM interconnect and bus clock requests over SMD. It stores the SMD RPM handle supplied by the parent platform device and exports helper functions used by RPM-based Qualcomm interconnect providers to check availability and send bandwidth or clock-rate requests.

## Important APIs/Data Structures

- `static struct qcom_smd_rpm *icc_smd_rpm`: global RPM SMD handle used by the exported helpers.
- `struct icc_rpm_smd_req`: local request payload with little-endian `key`, `nbytes`, and `value` fields for bandwidth votes.
- `RPM_KEY_BW`: bandwidth request key, encoded as `0x00007762`.
- `qcom_icc_rpm_smd_available()`: exported boolean helper returning whether `icc_smd_rpm` has been populated.
- `qcom_icc_rpm_smd_send(int ctx, int rsc_type, int id, u32 val)`: exported helper that packages a bandwidth request and sends it with `qcom_rpm_smd_write`.
- `qcom_icc_rpm_set_bus_rate(const struct rpm_clk_resource *clk, int ctx, u32 rate)`: exported helper for RPM bus clock resources. It uses `QCOM_RPM_SMD_KEY_RATE` and converts branch clocks to boolean on/off values.
- `qcom_interconnect_rpm_smd_driver`: platform driver named `icc_smd_rpm`.

## Control Flow

Probe obtains the RPM handle from `dev_get_drvdata(pdev->dev.parent)` and stores it in `icc_smd_rpm`; failure to get that handle returns `-ENODEV`. Once probed, other interconnect code can call the exported helpers. Bandwidth sends build an `icc_rpm_smd_req`, convert fields with `cpu_to_le32`, and call `qcom_rpm_smd_write(icc_smd_rpm, ctx, rsc_type, id, &req, sizeof(req))`. Bus-rate sends build a `clk_smd_rpm_req` and call `qcom_rpm_smd_write` with the clock resource type and ID. Remove clears the global handle.

## Dependencies

The file includes Linux interconnect-provider, module, platform-device, and Qualcomm SMD RPM headers, plus local `icc-rpm.h`. It depends on `qcom_rpm_smd_write`, `struct qcom_smd_rpm`, `struct clk_smd_rpm_req`, `QCOM_RPM_SMD_KEY_RATE`, and `struct rpm_clk_resource`. The driver is registered with `module_platform_driver` and exports GPL symbols for other Qualcomm interconnect modules.

## Integration Points

The platform driver binds to the platform name `icc_smd_rpm` and expects its parent device to carry a valid `qcom_smd_rpm` drvdata pointer. RPM interconnect providers integrate by checking `qcom_icc_rpm_smd_available()` and using `qcom_icc_rpm_smd_send()` or `qcom_icc_rpm_set_bus_rate()` to communicate bandwidth and clock-rate votes to RPM firmware.

## Risks

The global `icc_smd_rpm` handle is simple but process-wide, so probe/remove ordering matters. The exported send helpers do not check for `NULL` before calling `qcom_rpm_smd_write`; callers should ensure availability or rely on probe ordering. Payload endianness and key selection are critical because RPM firmware expects exact SMD request formats. Branch-clock conversion intentionally collapses nonzero rates to `1`, so callers must not expect frequency granularity for branch resources.

## Test/Build Signals

Build should verify the Qualcomm SMD RPM header and RPM interconnect header provide all referenced structs, constants, and symbols. Runtime signals include successful `icc_smd_rpm` probe, no "unable to retrieve handle to RPM" error, exported helpers being available to RPM interconnect providers, and successful RPM writes for bandwidth and bus clock votes. There are no local unit tests; practical validation is provider probe plus successful bandwidth/clock behavior on RPM-based Qualcomm platforms.
