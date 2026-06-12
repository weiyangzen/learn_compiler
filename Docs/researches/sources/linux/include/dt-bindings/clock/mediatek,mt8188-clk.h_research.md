# Research: sources/linux/include/dt-bindings/clock/mediatek,mt8188-clk.h

**Purpose:** Provides device-tree clock IDs for the MediaTek MT8188 SoC. The header is the shared ABI between MT8188 DTS files and the many MT8188 clock providers.

**Important APIs/data structures:** It defines hundreds of `CLK_*` macros for `TOPCKGEN`, `INFRACFG_AO`, `APMIXEDSYS`, `AUDIODSP`, `PERICFG_AO`, I2C wrapper blocks, GPU, VPP, WPE, image, IPE, camera, video decode/encode, and display blocks. `CLK_TOP_*`, `CLK_INFRA_*`, `CLK_VPP*_*`, `CLK_VDO*_*`, and `CLK_CAM_*` are the dominant namespaces.

**Control flow:** No runtime logic exists. The file supplies stable integer indexes that drivers map to clock descriptors and that DTS nodes reference in clock specifiers.

**Dependencies:** The header has no nested includes and uses `_DT_BINDINGS_CLK_MT8188_H` as its include guard.

**Integration points:** It connects multimedia-heavy MT8188 subsystems, including display pipelines, camera, image processors, video codecs, audio DSP, peripheral buses, and PLL sources, to the common clock framework.

**Risks:** The file contains many provider-local ranges, so duplicated or shifted values can silently bind a DTS consumer to the wrong clock. Display/video names with close variants such as monitor, DPI, DPINTF, and VPP clocks require strict driver alignment.

**Test/build signals:** Build coverage should include dtbs using MT8188, clock driver compilation, and validation that every driver clock table covers the maximum ID implied by its `*_NR_CLK` macro.
