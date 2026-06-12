# Research: sources/linux/drivers/net/wireless/ath/ath10k/txrx.h

## Purpose
Declares common ath10k TX/RX helper APIs for TX completion and peer mapping.

## Important APIs/Data Structures
The header declares `ath10k_txrx_tx_unref`, peer lookup by vdev/address or peer ID, wait helpers for peer creation/deletion, and HTT peer map/unmap event handlers. It includes `htt.h` for HTT event and completion types.

## Control Flow
No control flow is implemented here. The prototypes define the contract used by HTT/mac code: TX completions release pending MSDUs and peer events maintain host peer state.

## Dependencies
Depends on ath10k core types, HTT structures, and Ethernet address types available through included headers.

## Integration Points
HTT RX/TX event processing includes this header to call common functions. MAC peer lifecycle code can wait on firmware map state through the declared wait helpers.

## Risks
Function callers must hold required locks where implementation expects them, particularly `data_lock` for direct peer lookup helpers. Passing stale vdev IDs or peer IDs can produce timeouts or warnings rather than successful synchronization.

## Test/Build Signals
Compilation validates callers against the shared API. Runtime validation comes from peer mapping events, TX completion flow, and absence of unresolved symbols in ath10k modules.
