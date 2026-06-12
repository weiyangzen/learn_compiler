# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_abi.h

## Purpose
This header defines firmware ABI symbols and data structures for PF mailbox commands and shared-buffer devlink operations.

## Important APIs and Data Structures
- `NFP_MBOX_SYM_NAME`, mailbox offsets, and `NFP_MBOX_SYM_MIN_SIZE` define the runtime-symbol mailbox layout.
- `enum nfp_mbox_cmd` names PF mailbox commands for shared-buffer get/set and PCIe ABM enable/disable.
- `struct nfp_shared_buf`, `struct nfp_shared_buf_pool_id`, `struct nfp_shared_buf_pool_info_get`, and `struct nfp_shared_buf_pool_info_set` mirror firmware/devlink shared-buffer state.
- Shared-buffer symbol names identify firmware tables with counts and descriptors.

## Control Flow
There is no executable flow; it is an ABI contract consumed by mailbox and devlink code. The layout determines how callers pack command input/output and how firmware interprets shared-buffer requests.

## Dependencies
It only depends on Linux fixed-width types. Consumers include `nfp_main.c` for mailbox command execution and shared-buffer/devlink helpers declared in `nfp_main.h`.

## Integration Points
`nfp_mbox_cmd()` in `nfp_main.c` uses the mailbox offsets and symbol name. `nfp_devlink.c` exposes shared-buffer pool get/set callbacks that ultimately use these command payloads through helpers declared in `nfp_main.h`.

## Risks
All fields are little-endian ABI fields; incorrect conversion at call sites will misconfigure firmware. The mailbox command list is finite and older firmware may not expose the symbol, requiring callers to handle `-EOPNOTSUPP`.

## Test and Build Signals
Build signal is inclusion by PF/devlink code. Runtime signals include successful devlink shared-buffer pool get/set, mailbox timeout/error handling, and correct behavior when firmware omits mailbox symbols.
