# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.h

## Purpose
- This header defines XGMAC/XGENET/AXGMAC/PCS block offsets, reset/clock bits, MAC configuration bits, pause/RSIF/CLE bypass registers, MSS/stat/drop registers, and XGMAC ops declarations.
- It is the variant-specific register contract for `xgene_enet_xgmac.c`.

## Important APIs/Data Structures
- Constants cover X2 and AXG block offsets, XGENET config/reset/clock registers, clock/reset bit masks, AXGMAC config and station/frame registers, MCX/XGENET gate and ECM/RSIF/CLE registers, pause thresholds, MSS registers, debug/spare registers, and PCS control reset.
- Exports `xgene_xgmac_ops` and `xgene_xgport_ops`.

## Control Flow
- No executable flow; XGMAC implementation uses these constants during reset, initialization, link polling, flow-control programming, MSS setup, and CLE bypass.
- Main setup references the exported ops tables for XGMII/default hardware paths.

## Dependencies
- Requires shared bit helper `xgene_set_bits()` and ops table type definitions through the include context.
- Used alongside `xgene_enet_hw.h` for common descriptor and generic register definitions.

## Integration Points
- Provides XGMAC-specific definitions while keeping the common driver code ops-based.
- The exported ops bind this variant into the main netdev lifecycle.

## Risks
- Offset and bit definitions span several related hardware blocks; mistakes can reset or configure the wrong block.
- Pause threshold and RSIF/CLE constants are performance and correctness sensitive under heavy traffic.

## Test/Build Signals
- Build signal is successful XGMAC implementation compilation against this header.
- Runtime signal is correct XGMAC reset, link, flow-control, and frame-size behavior.
