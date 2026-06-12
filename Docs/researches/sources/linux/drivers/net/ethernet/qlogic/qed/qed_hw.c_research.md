# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_hw.c

## Purpose
`qed_hw.c` implements the QED low-level hardware access layer for PF BAR/GRC access. It owns PTT window allocation, register read/write helpers, PXP pretend programming, DMAE command execution, and hardware error reporting. Higher layers use this file whenever they need to address device registers, copy data through BAR windows, or move larger payloads via the DMA engine.

## Important APIs and Data Structures
- `struct qed_ptt` represents one PXP external BAR window, including its pool list node, window index, cached `pxp_ptt_entry`, and owning hwfn id.
- `struct qed_ptt_pool` maintains all PTTs for a hwfn, with reserved PTTs excluded from the free list and a `spinlock_t` protecting allocation.
- `qed_ptt_pool_alloc/free`, `qed_ptt_acquire_context`, and `qed_ptt_release` manage PTT lifecycle and timeout behavior for sleepable and atomic callers.
- `qed_wr`, `qed_rd`, `qed_memcpy_from`, and `qed_memcpy_to` are the primary GRC/BAR access APIs.
- `qed_fid_pretend`, `qed_port_pretend`, `qed_port_unpretend`, and `qed_port_fid_pretend` program PXP pretend metadata for cross-function or cross-port access.
- DMAE helpers include `qed_dmae_info_alloc/free`, `qed_dmae_host2grc`, `qed_dmae_grc2host`, `qed_dmae_host2host`, and `qed_dmae_sanity`.
- `qed_hw_err_notify` centralizes HW error notification to the driver and management firmware.

## Control Flow
PTT allocation initializes every PTT window with an invalid offset and places non-reserved entries on a free list. Callers acquire a PTT from the list, perform register or memory access, and release it back. Register access calls `qed_set_ptt`, which checks whether the target address is already inside the current PTT window; if not, it updates the PXP admin window with `qed_ptt_set_win` and returns the BAR-relative address used by `REG_RD` or `REG_WR`.

DMAE execution is serialized by `p_hwfn->dmae_info.mutex`. Public wrappers select source/destination address types, convert GRC byte addresses to dword addresses, and call `qed_dmae_execute_command`. That function builds opcode fields, writes completion metadata, splits large transfers into `DMAE_MAX_RW_SIZE` sub-operations, posts each command into DMAE command memory, and waits on the coherent completion word. Virtual host buffers are staged through the per-hwfn intermediate coherent buffer.

## Dependencies
This file depends on Linux DMA APIs, locking primitives, delay helpers, PCI device context, QED register macros, HSI structures such as `dmae_cmd` and `pxp_ptt_entry`, and core QED state from `struct qed_hwfn` and `struct qed_dev`. It calls into MCP/debug/error paths through `qed_hw_error_occurred` and `qed_mcp_send_raw_debug_data`.

## Integration Points
The init path uses `qed_wr`, `qed_rd`, and DMAE operations to load firmware init data. Interrupt, iSCSI, LL2, SR-IOV, and management paths use PTTs for register access. `qed_dmae_sanity` is invoked by init callbacks to verify DMAE readiness. `qed_vfid_to_concrete` and pretend helpers integrate with SR-IOV and per-function register operations.

## Risks
PTT leaks can stall callers until the acquire timeout expires. Wrong PTT ownership or stale pretend state can direct writes at the wrong function or port. DMAE failures are hardware-facing and can trigger recovery; incorrect address type or length handling can corrupt host or device memory. `qed_memcpy_hw` copies only whole dwords, so callers must provide dword-aligned sizes. During recovery, DMAE commands are skipped as successful, so callers must tolerate no-op transfers in that state.

## Test and Build Signals
Build coverage requires the QED driver to compile with register, HSI, DMAE, and MCP declarations available. Runtime signals include successful DMAE sanity checks, absence of PTT acquire timeouts, no DMAE wait timeouts, and no `QED_HW_ERR_DMAE_FAIL` notifications. Hardware init, interrupt setup, and protocol start flows indirectly exercise most exported helpers.
