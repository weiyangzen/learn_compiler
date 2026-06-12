# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_hw.h

## Purpose
`qed_hw.h` declares the public low-level hardware access contract for QED internals. It exposes PTT window management, register and memory BAR access, PXP pretend helpers, DMAE setup and transfer APIs, QM PQ parameter shape, firmware data initialization, DMAE self-test, and hardware error reporting.

## Important APIs and Data Structures
- `enum reserved_ptts` defines fixed PTT slots for engineering diagnostics, user space, main flow, and DPC use.
- DMAE command constants describe command size, completion value, endian mode, client count, and minimal wait timing.
- PTT APIs include `qed_ptt_pool_alloc`, `qed_ptt_pool_free`, `qed_ptt_get_hw_addr`, `qed_ptt_get_bar_addr`, `qed_ptt_set_win`, and `qed_get_reserved_ptt`.
- Register and memory access APIs include `qed_wr`, `qed_rd`, `qed_memcpy_from`, and `qed_memcpy_to`.
- Pretend APIs include `qed_fid_pretend`, `qed_port_pretend`, `qed_port_unpretend`, `qed_port_fid_pretend`, and `qed_vfid_to_concrete`.
- `union qed_qm_pq_params` carries protocol-specific queue mapping data for iSCSI, core, Ethernet, and RoCE.
- DMAE and error APIs include `qed_dmae_idx_to_go_cmd`, `qed_dmae_info_alloc/free`, `qed_dmae_sanity`, and `qed_hw_err_notify`.

## Control Flow
This header does not implement control flow, but it defines the order expected by users: allocate the PTT pool, acquire or fetch a PTT, program a window or pretend state as needed, perform `qed_rd` or `qed_wr`, and release non-reserved PTTs. DMAE users allocate DMAE info during hwfn setup, execute transfers after hardware readiness, and free coherent resources during teardown.

## Dependencies
The header includes Linux type, bit operation, slab, and string support plus `qed.h` and `qed_dev_api.h`. It forward declares `struct qed_ptt` so callers can hold opaque PTT pointers while implementation details remain in `qed_hw.c`.

## Integration Points
Almost every hardware-facing QED module includes this header. `qed_init_ops.c` uses register and DMAE primitives for firmware init. `qed_init_fw_funcs.c` uses queue mapping and DMAE/GRC helpers. `qed_int.c` uses PTT and register access for IGU/CAU/AEU control. `qed_iscsi.c` uses memory copy helpers for storm statistics and PTT acquisition for stats collection.

## Risks
The API exposes raw hardware addresses and opaque PTTs, so misuse can be difficult to detect at compile time. Callers must understand whether a PTT is reserved or should be released. DMAE functions require correct source/destination address semantics and dword sizes. Pretend APIs can change register access context and require discipline from callers.

## Test and Build Signals
Build success verifies that HSI constants, `struct qed_hwfn`, `enum qed_hw_err_type`, and DMA types are visible. Runtime validation is indirect: successful firmware init, DMAE sanity, interrupt setup, and protocol bring-up confirm that this API contract is coherent.
