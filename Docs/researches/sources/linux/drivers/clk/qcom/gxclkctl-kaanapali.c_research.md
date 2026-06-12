# Research: sources/linux/drivers/clk/qcom/gxclkctl-kaanapali.c

## Purpose
Implements a minimal GX clock-control provider for Kaanapali-family platforms. It does not expose a clock array; it mainly registers a GX GDSC power domain block via the common Qualcomm clock-controller infrastructure.

## Important APIs/data structures
- `struct gdsc gx_clkctl_gx_gdsc` describes the single GX power domain, including wait values, retention, polling behavior, and a custom `power_on` hook `gdsc_gx_do_nothing_enable`.
- `gx_clkctl_gdscs[]` exports that GDSC by the DT binding ID.
- `gx_clkctl_regmap_config` defines the small register space.
- `gx_clkctl_kaanapali_desc` sets `.use_rpm = true` and only carries regmap/GDSC metadata.

## Control flow
Static data defines one GDSC and the descriptor. `gx_clkctl_kaanapali_probe()` just calls `qcom_cc_probe()` with that descriptor. The common helper handles mapping and provider registration. The OF table matches `"qcom,glymur-gxclkctl"`, `"qcom,kaanapali-gxclkctl"`, and `"qcom,sm8750-gxclkctl"`.

## Dependencies
- Qualcomm `gdsc` and common clock-controller helper code.
- Device-tree binding IDs from `qcom,kaanapali-gxclkctl.h`.
- RPM-backed access implied by `.use_rpm = true`.

## Integration points
- Exposes one GX power domain to other GPU-related blocks.
- Shares the generic `qcom_cc_probe()` registration path instead of local mapping logic.
- Integrates with platforms that split GX power control out of the main GPUCC block.

## Risks
- Because there are no local clocks or resets, the file’s correctness is almost entirely in the GDSC register offsets and flags.
- `.use_rpm = true` means failures can be environmental, not purely local to this file.
- The custom `power_on` callback is a behavioral contract with the GDSC framework; changing it without understanding GX semantics is risky.

## Test/build signals
- Build success is simple: the file only depends on common helper headers and the DT binding.
- Probe validation is successful registration of the GX power domain through `qcom_cc_probe()`.
- There are no unit tests or custom diagnostics in-file.
