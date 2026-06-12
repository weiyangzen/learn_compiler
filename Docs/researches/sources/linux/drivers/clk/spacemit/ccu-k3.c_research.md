# Research: sources/linux/drivers/clk/spacemit/ccu-k3.c

## Purpose
This file defines the SpacemiT K3 clock topology, covering eight PLLs, shared MPMU clocks, a large APBC peripheral set, an APMU performance domain, and a DCIU DMA domain. It serves as the K3-specific description layer above the reusable SpacemiT CCU helpers.

## Important APIs/Data Structures
The file uses `CCU_PLLA_DEFINE` for K3's PLLA-style registers and many `CCU_MUX_*`, `CCU_DIV_*`, and `CCU_GATE_*` macros for downstream clocks. `k3_ccu_pll_hws[]`, `k3_ccu_mpmu_hws[]`, `k3_ccu_apbc_hws[]`, `k3_ccu_apmu_hws[]`, and `k3_ccu_dciu_hws[]` map dt-binding IDs to concrete `clk_hw` instances, each wrapped by `struct spacemit_ccu_data`.

## Control Flow
Like `ccu-k1.c`, nearly all behavior is encoded in static tables and macro-generated objects. Runtime logic is limited to `k3_ccu_probe()` calling `spacemit_ccu_probe()`, which uses the matched `spacemit_ccu_data` block to register clocks, wire the optional PLL lock-status regmap for `spacemit,k3-pll`, and publish reset auxiliaries for domains that specify `reset_name`.

## Dependencies
The file depends on `ccu_common`, `ccu_pll`, `ccu_mix`, and `ccu_ddn` helpers, plus K3-specific register offsets from `soc/spacemit/k3-syscon.h` and public clock IDs from `dt-bindings/clock/spacemit,k3-clocks.h`. It also depends on the Linux common clock framework and platform-driver plumbing.

## Integration Points
`of_k3_ccu_match[]` binds one driver to `spacemit,k3-pll`, `spacemit,k3-syscon-mpmu`, `spacemit,k3-syscon-apbc`, `spacemit,k3-syscon-apmu`, and `spacemit,k3-syscon-dciu`. The clock names exported by this file feed SoC peripherals such as UARTs, I2S blocks, PCIe ports, EMACs, display pipes, and DMA engines.

## Risks
K3 has more cross-domain coupling than K1: multiple I2S system-clock selectors/dividers, performance clocks with FC-trigger semantics, and a large number of parent arrays whose order must match hardware encodings exactly. Any mismatch between `k3_ccu_*_hws[]` indices and the dt-binding header would break device tree consumers without local compile errors inside this file.

## Test/Build Signals
This file builds as a module platform driver and imports `CLK_SPACEMIT`. Healthy runtime signals are successful registration for each matched K3 syscon node, no PLL lock polling failures, and no missing-clock errors from consumers using K3 clock IDs.
