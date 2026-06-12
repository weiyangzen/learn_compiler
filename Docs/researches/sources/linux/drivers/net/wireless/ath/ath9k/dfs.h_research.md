# Research: sources/linux/drivers/net/wireless/ath/ath9k/dfs.h

## Purpose
`dfs.h` declares the ath9k DFS PHY-error processing entry point and provides a no-op stub when certified DFS support is disabled.

## Important APIs/Data Structures
- Includes `../dfs_pattern_detector.h`.
- Under `CONFIG_ATH9K_DFS_CERTIFIED`, declares `ath9k_dfs_process_phyerr(struct ath_softc *sc, void *data, struct ath_rx_status *rs, u64 mactime)`.
- Without certified DFS, defines an inline empty `ath9k_dfs_process_phyerr()`.

## Control Flow
- Compile-time control chooses real DFS processing or no-op behavior.

## Dependencies
- Depends on ath9k softc/RX status declarations from including contexts and the DFS pattern detector interface.
- Implemented by `dfs.c` in certified builds.

## Integration Points
- RX PHY-error paths can call the function unconditionally and rely on config-selected behavior.
- `channel.c` radar filter enabling pairs with the real implementation.

## Risks
- Builds without `CONFIG_ATH9K_DFS_CERTIFIED` silently discard DFS pulse processing through the stub.
- Prototype changes affect RX paths and DFS implementations.

## Test/Build Signals
- Build both certified and non-certified DFS configs.
- Runtime signal for enabled builds is radar detection; disabled builds should not perform DFS processing through this API.
