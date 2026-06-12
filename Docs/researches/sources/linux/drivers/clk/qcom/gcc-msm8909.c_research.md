# Research: sources/linux/drivers/clk/qcom/gcc-msm8909.c

## Purpose

`gcc-msm8909.c` implements the Global Clock Controller driver for Qualcomm MSM8909. It describes a more modern GCC than `gcc-msm8660.c`, but still simpler than Milos: it registers shared PLLs, many `clk_rcg2` programmable sources, peripheral branch clocks, a set of multimedia-oriented GDSCs, and a moderate reset-controller surface. The file is especially focused on BLSP serial blocks, camera, display/MDSS, GPU (`oxili`), Venus video, VFE, USB HS, SDCC, crypto, PRNG, and BIMC-related clocks.

## Important APIs and Data Structures

- Shared root clocks are split between multiple helper styles:
  - `struct clk_alpha_pll` plus `struct clk_alpha_pll_postdiv` for `gpll0`, `gpll2`, and `bimc_pll`.
  - `struct clk_pll` plus `struct clk_regmap` vote wrapper for `gpll1` / `gpll1_vote`.
  This mixed use shows MSM8909 sits between older and newer Qualcomm clock hardware generations.
- The early/postdiv split (`gpll0_early` -> `gpll0`, `gpll2_early` -> `gpll2`, `bimc_pll_early` -> `bimc_pll`) is deliberate. The early nodes use fixed ops to avoid changing rates of shared PLLs, while the exported postdiv nodes use read-only post-divider ops for the same reason.
- `struct parent_map` and `struct clk_parent_data` arrays define small reusable parent families such as XO-only, XO+GPLL0, XO+GPLL0+BIMC, and other combinations used by the RCGs.
- `struct freq_tbl` arrays capture valid rates for each subsystem: APSS AHB, BLSP I2C/SPI/UART, camera clocks, CSI timers, crypto, GPU, MDP, SDCC, USB HS system, VFE, VCODEC, and more.
- `struct clk_rcg2` is the main programmable source abstraction. Nearly every rate-configurable path uses it, including BLSP apps clocks, multimedia clocks, general-purpose clocks, SDCC, USB HS, and BIMC-related sources. Some important cases use special flags:
  - `CLK_GET_RATE_NOCACHE` on `bimc_ddr_clk_src` and `bimc_gpu_clk_src`, implying these rates may change outside normal cached assumptions.
  - `clk_rcg2_floor_ops` on SDCC apps sources, indicating floor-style shared rate behavior.
  - `CLK_SET_RATE_PARENT` on certain byte/pixel-style sources and many branch consumers, allowing propagation back into the clock tree.
- `struct clk_branch` exposes final gates for all major consumers. The file consistently uses `clk_branch2_ops`, aligning it with newer branch programming helpers.
- `struct gdsc` power domains (`mdss_gdsc`, `oxili_gdsc`, `venus_gdsc`, `venus_core0_gdsc`, `vfe_gdsc`) register multimedia power domains alongside the clocks. `venus_core0_gdsc` sets `HW_CTRL`, showing at least one domain is expected to participate in hardware-managed sequencing.
- `struct qcom_reset_map gcc_msm8909_resets[]` exposes resets for BLSP, camera, crypto, MDSS, GPU, PDM, PRNG, USB PHY, SDCC, Venus, and subsystem restart.
- `struct qcom_cc_desc gcc_msm8909_desc` is the top-level descriptor used by `qcom_cc_probe()`.

## Control Flow

The runtime flow again comes from static graph construction followed by common registration:

1. The file defines DT input ordering for XO, sleep clock, and DSI-derived clocks.
2. It registers shared root generators: alpha-PLL based `gpll0`, `gpll2`, `bimc_pll`, and legacy-style `gpll1` with a vote gate.
3. Parent maps and frequency tables are declared for each subsystem family.
4. A large collection of `clk_rcg2` sources is instantiated for APSS, BLSP, camera, GPU, display, USB, SDCC, BIMC, and video paths.
5. Branch clocks are layered on top of those sources to provide leaf clocks to bus fabrics and device drivers. Many of those branches propagate rate requests back upstream.
6. Multimedia GDSCs and reset mappings are declared.
7. The end-of-file descriptor (`gcc_msm8909_desc`) aggregates regmap configuration, clocks, resets, and GDSCs.
8. `gcc_msm8909_probe()` hands that descriptor to `qcom_cc_probe()`, and the platform driver is registered by `core_initcall`.

The file itself contains almost no procedural logic beyond probe/init/exit; correctness depends on the static wiring of offsets, parent maps, frequency tables, and array indices.

## Dependencies

- Linux platform, module, OF, regmap, reset, and clock-provider infrastructure.
- Qualcomm local helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device tree binding `dt-bindings/clock/qcom,gcc-msm8909.h` for exported clock IDs and the ordering of DT-provided parent clocks.
- External DT-provided parents are part of the graph: XO, sleep clock, and DSI PLL/byte clocks are enumerated explicitly at the start of the file.
- The regmap interface is configured as 32-bit, stride-4, with `max_register = 0x80000`.

## Integration Points

- Device tree compatibility is `"qcom,gcc-msm8909"`.
- Clock consumers use the exported IDs that map to `gcc_msm8909_clocks[]`. The visible consumer clusters are BLSP, camera/CAMSS, MDSS, Oxili GPU, Venus/VFE multimedia, SDCC, USB HS, crypto, PRNG, and BIMC-related logic.
- Multimedia blocks integrate through the GDSC provider interface. Display, GPU, Venus, and VFE users depend on both clock registration and the corresponding power domains exported here.
- The file integrates external display-related parents (`DT_DSI0PLL`, `DT_DSI0PLL_BYTE`) into the clock tree, so some display byte/pixel clocks are rooted in DSI PLL outputs that originate outside the GCC block.
- Reset-controller clients can control peripheral resets and subsystem restart through `gcc_msm8909_resets[]`.
- `CLK_GET_RATE_NOCACHE` on BIMC-related sources indicates integration with hardware or firmware state that may change rates asynchronously relative to the kernel's cached view.

## Risks

- Shared PLLs are intentionally treated as fixed/read-only in several places. Changing those semantics would risk destabilizing unrelated consumers because many subsystems share the same roots.
- The driver mixes internal GCC-generated clocks with externally supplied DSI clocks. Parent-map or DT-order mistakes here would be subtle and likely appear as display timing failures.
- Multimedia integration spans clocks, GDSCs, and resets. A mismatch across those three tables can break camera, display, GPU, or Venus bring-up in non-obvious ways.
- `CLK_GET_RATE_NOCACHE` sources imply the normal cached-rate assumptions are unsafe. Removing or misunderstanding that flag could create stale-rate behavior for BIMC-related consumers.
- `venus_core0_gdsc` uses `HW_CTRL`; incorrect expectations about software versus hardware ownership of that domain can cause power sequencing bugs.
- As with other GCC drivers, array order must remain consistent with the binding IDs. The file has a large `gcc_msm8909_clocks[]` table, so accidental misalignment is an ongoing maintenance hazard.

## Test and Build Signals

- Build signal: the file depends on both alpha-PLL and legacy PLL helper layers, plus GDSC support. Successful compilation shows MSM8909 still uses a hybrid clock implementation path in the tree.
- Initialization signal: `core_initcall(gcc_msm8909_init)` registers the clock controller early in boot, before many multimedia and serial consumers can probe.
- Probe signal: `gcc_msm8909_probe()` is a direct `qcom_cc_probe()` wrapper. That means local runtime behavior is mostly a function of descriptor correctness rather than custom probe code.
- Runtime validation points are broad but concrete: BLSP serial devices, SDCC, camera/CSI/VFE, MDSS display clocks, Oxili GPU clocks, Venus codec clocks, USB HS system clocks, crypto, PRNG, and power-domain registration for MDSS/Oxili/Venus/VFE all depend on this file.
- There are no in-file tests, debug assertions, or special recovery paths. The main observable signals are successful platform-driver probe, correct clock tree exposure, correct GDSC registration, and subsystem bring-up on hardware or integration tests.
