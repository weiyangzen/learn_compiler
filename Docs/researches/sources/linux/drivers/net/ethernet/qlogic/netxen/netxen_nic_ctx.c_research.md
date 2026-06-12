# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic_ctx.c

## Purpose
- Implements NetXen firmware command issuance, RX/TX context creation/destruction, minidump template setup, PHY/MTU firmware commands, and hardware ring allocation/freeing.
- Bridges host ring memory with firmware-owned context state for both legacy P2 and newer firmware-command-based devices.

## Important APIs/Data Structures
- `netxen_issue_cmd()` serializes CDRP firmware commands through CRB registers under `netxen_api_lock()`.
- Minidump setup uses `netxen_get_minidump_template_size()`, `netxen_get_minidump_template()`, `netxen_check_template_checksum()`, and public `netxen_setup_minidump()`.
- Firmware command wrappers include `nx_fw_cmd_set_mtu()`, `nx_fw_cmd_set_gbe_port()`, `nx_fw_cmd_query_phy()`, and `nx_fw_cmd_set_phy()`.
- Context creation helpers include `nx_fw_cmd_create_rx_ctx()`, `nx_fw_cmd_create_tx_ctx()`, and their destroy counterparts.
- `netxen_alloc_hw_resources()` and `netxen_free_hw_resources()` are the public allocation lifecycle for DMA rings and firmware contexts.
- Static register maps `ctx_addr_sig_regs` and `recv_crb_registers` describe legacy per-function context and consumer/producer CRB placement.

## Control Flow
- Firmware commands write signature and arguments to CRB registers, set the command bit, poll until firmware returns a response, copy requested response arguments, and release the API semaphore.
- Minidump setup queries template size/version, allocates a template buffer, asks firmware to DMA the template into coherent memory, verifies checksum, converts words to CPU endian, and initializes capture defaults.
- New RX context creation allocates host request and card response DMA buffers, describes RDS/SDS rings and capabilities, issues `NX_CDRP_CMD_CREATE_RX_CTX`, and stores firmware-provided CRB addresses and context ids.
- New TX context creation allocates request/response buffers, describes the command ring and dummy DMA area, issues `NX_CDRP_CMD_CREATE_TX_CTX`, and stores producer CRB and TX context id.
- Legacy P2 initialization fills a shared `netxen_ring_ctx`, writes its DMA address and signature into per-port CRBs, and uses static CRB mappings.
- Hardware allocation creates the shared context, TX descriptor ring, RDS descriptor rings, and SDS rings, then either attaches firmware contexts for non-P2 hardware or initializes the old context for P2.

## Dependencies
- Depends on `netxen_nic.h` and `netxen_nic_hw.h` for adapter state, firmware ABI structures, CRB constants, ring sizes, and IO helpers.
- Uses coherent DMA allocation/freeing, sleeping firmware polls, kernel logging, endian conversion, and device logging.
- Requires previously initialized adapter fields such as `pdev`, `netdev`, `portnum`, `max_rds_rings`, `max_sds_rings`, `tx_ring`, `recv_ctx` ring arrays, and dummy DMA.

## Integration Points
- Called by main driver bring-up/reset paths to allocate hardware resources and create firmware contexts.
- Provides PHY/MTU/GbE link firmware commands used by ethtool and netdev configuration paths.
- Exposes minidump setup consumed by firmware dump and ethtool dump support.
- Populates CRB pointers consumed by TX/RX data path and interrupt/status ring processing in other NetXen files.

## Risks
- Firmware command polling can block for up to `NX_OS_CRB_RETRY_COUNT` milliseconds and returns firmware-specific codes that are collapsed to Linux errors in wrappers.
- Allocation cleanup must unwind all partially allocated rings; missed frees would leak coherent DMA memory.
- Non-P2 context attach uses `__NX_FW_ATTACHED`; incorrect bit handling can skip create or destroy commands.
- Hardware ABI structures rely on exact endian conversion and DMA address splitting; mistakes can prevent firmware from finding rings.
- Minidump template retrieval returns success even after some firmware copy mismatch paths, so callers rely on checksum and state fields for validity.

## Test/Build Signals
- Build signal is successful linking of firmware command wrappers referenced by ethtool and main driver code.
- Runtime signals include successful device open/reset, valid RX/TX context ids, working producer/consumer CRBs, and no DMA allocation leaks on failure injection.
- Tests should exercise P2 legacy context, P3 firmware context, MTU change, PHY read/write, minidump unsupported firmware, and repeated reset/open/close cycles.
