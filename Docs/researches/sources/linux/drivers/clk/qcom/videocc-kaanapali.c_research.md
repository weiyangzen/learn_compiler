# Research: sources/linux/drivers/clk/qcom/videocc-kaanapali.c

## Purpose
This file implements the Kaanapali VIDEO_CC block, a relatively large video clock controller with four PLLs, several MVS pipelines, VPP subdomains, freerun clocks, five GDSCs, reset lines, and extra hardware-recommended register programming.

## Important APIs/data structures
- `struct clk_alpha_pll video_cc_pll0..video_cc_pll3`: four Taycan EKO T PLLs with different base frequencies for the MVS and VPP subdomains.
- `struct clk_rcg2` roots for AHB, MVS0, MVS0A, MVS0B, MVS0C, and XO clocks.
- `struct clk_branch` gates for MVS0, MVS0A/B/C, VPP0/VPP1, shift clocks, and freerun clocks.
- `struct clk_mem_branch video_cc_mvs0_freerun_clk`: the notable nonstandard clock gate, combining a branch gate with memory enable/ack sequencing.
- `struct gdsc` instances for MVS0, MVS0C, MVS0A, and VPP0/VPP1 power domains.
- `static const struct qcom_reset_map video_cc_kaanapali_resets[]`: interface, domain, freerun, and XO reset entries.
- `clk_kaanapali_regs_configure()`: custom register-programming hook that enables clock-on sync and programs `ACCU_CFG_MASK` in five GDSC-related CFG3 registers.
- `static const struct qcom_cc_driver_data video_cc_kaanapali_driver_data`: exposes PLL, critical CBCR, and register-configuration metadata.

## Control flow
- The file statically declares PLLs, frequency tables, branches, power domains, resets, and critical clocks.
- Probe is a thin wrapper that passes `video_cc_kaanapali_desc` to `qcom_cc_probe()`.
- The shared CC core is expected to configure all four PLLs, force critical clocks on, run `clk_kaanapali_regs_configure()`, and register clocks, resets, and GDSCs.
- `use_rpm = true` indicates RPM-aware handling in the common layer.

## Dependencies
- Qualcomm PLL, RCG, branch, divider, memory-branch, GDSC, reset, and common CC support.
- Device-tree clock IDs from `dt-bindings/clock/qcom,kaanapali-videocc.h`.
- Platform-device and regmap support.

## Integration points
- Matches `compatible = "qcom,kaanapali-videocc"`.
- Publishes the video clock tree, resets, and power domains consumed by the Kaanapali video subsystem.
- Uses custom driver-data hooks to apply mandatory hardware register programming during probe.

## Risks
- This is one of the more complex files in the set; there are many coupled clock, reset, and power-domain entries, so index drift is a real maintenance hazard.
- `video_cc_mvs0_freerun_clk` uses memory-enable acknowledgment semantics, which is more failure-prone than a plain branch gate if the ack masks or inversion rules change.
- `clk_kaanapali_regs_configure()` writes several hard-coded tuning registers; these magic values are essential bring-up state but are easy to regress during refactoring.

## Test/build signals
- Build signal is alignment with the Kaanapali VIDEO_CC binding header and successful compilation of `clk_mem_branch` support.
- Runtime validation should include PLL programming, GDSC registration, custom register writes, and functional availability of the MVS/VPP clock paths.
- No explicit unit tests or self-tests exist in the file.
