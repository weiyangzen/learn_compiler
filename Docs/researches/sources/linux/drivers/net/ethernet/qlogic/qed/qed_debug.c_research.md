# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_debug.c

## Purpose

`qed_debug.c` implements QLogic/Marvell QED NIC debug collection and formatting. It converts firmware-provided debug metadata into runtime dump routines for GRC registers and memories, idle checks, MCP trace, register/IGU FIFOs, protection overrides, firmware asserts, ILT state, PHY/TBUS data, and bundled "all data" regdump output. The file also contains parser/formatter helpers that convert several binary dump features into printable diagnostic text.

The implementation is split into a low-level dump engine that reads hardware via `qed_rd()`, `qed_wr()`, DMAE, PTT windows, pretend contexts, and MCP/NVRAM commands, and a public wrapper layer that exposes feature-sized buffers to callers through the APIs declared in `qed_debug.h`.

## Important APIs and Data Structures

- Public wrapper APIs implemented near the end include `qed_dbg_grc()`, `qed_dbg_idle_chk()`, `qed_dbg_reg_fifo()`, `qed_dbg_igu_fifo()`, `qed_dbg_protection_override()`, `qed_dbg_fw_asserts()`, `qed_dbg_ilt()`, `qed_dbg_mcp_trace()`, matching `*_size()` functions, `qed_dbg_all_data()`, `qed_dbg_all_data_size()`, `qed_dbg_feature()`, `qed_dbg_feature_size()`, `qed_get_debug_engine()`, `qed_set_debug_engine()`, `qed_dbg_pf_init()`, and `qed_dbg_pf_exit()`.
- Internal per-feature callbacks are described by `qed_features_lookup[]`, which maps feature names to `get_size`, `perform_dump`, `print_results`, and `results_buf_size` callbacks.
- Debug state is carried through `struct qed_hwfn`, `struct qed_dev`, `struct dbg_tools_data`, `struct dbg_tools_user_data`, `struct qed_dbg_feature`, `struct virt_mem_desc`, and `struct qed_ptt`. Most definitions come from included QED headers.
- Firmware/debug metadata is accessed through `p_hwfn->dbg_arrays[]`, with indexes such as `BIN_BUF_DBG_MODE_TREE`, `BIN_BUF_DBG_DUMP_REG`, `BIN_BUF_DBG_DUMP_MEM`, `BIN_BUF_DBG_IDLE_CHK_RULES`, `BIN_BUF_DBG_IDLE_CHK_REGS`, `BIN_BUF_DBG_IDLE_CHK_IMMS`, `BIN_BUF_DBG_ATTN_BLOCKS`, and `BIN_BUF_DBG_ATTN_REGS`.
- Local metadata structures include `framing_mode_defs`, `chip_defs`, `hw_type_defs`, `rbc_reset_defs`, `storm_defs`, `grc_param_defs`, `rss_mem_defs`, `vfc_ram_defs`, `big_ram_defs`, `phy_defs`, and parser structures for REG FIFO, IGU FIFO, and protection override records.
- Idle-check predicates are implemented by `cond0()` through `cond14()` and dispatched through `cond_arr[]` using rule metadata.
- Important constants define dump sizing and layout: `REG_DUMP_LEN_SHIFT`, `IDLE_CHK_*_DWORDS`, FIFO element/depth sizes, VFC command/response sizes, `REGDUMP_HEADER_*`, `REGDUMP_MAX_SIZE`, `ILT_DUMP_MAX_SIZE`, and feature enum values in `enum debug_print_features`.

## Control Flow

Initialization starts in `qed_dbg_pf_init()`, which sets the tools version, locates debug values after init values in the loaded firmware blob, populates `p_hwfn->dbg_arrays[]` through `qed_dbg_set_bin_ptr()` and `qed_dbg_user_set_bin_ptr()`, and selects engine 0 for debug by default. `qed_dbg_dev_init()` lazily derives chip, mode, port, PF, VF, and GRC parameter state before feature dumps.

Generic feature collection flows through `qed_dbg_feature()`: acquire a PTT with `qed_ptt_acquire()`, call `qed_dbg_dump()`, copy the feature buffer to the caller, set `num_dumped_bytes`, and release the PTT. `qed_dbg_dump()` uses `qed_features_lookup[]` to compute size, allocate `feature->dump_buf` with `vmalloc()`, perform the dump, optionally format parseable dumps into text via `format_feature()`, and keep binary data when `cdev->dbg_bin_dump` is set.

GRC dump flow uses `qed_dbg_grc_get_dump_buf_size()` and `qed_dbg_grc_dump()` around `qed_grc_dump()`. `qed_grc_dump()` writes global params, dumps reset registers, takes blocks out of reset, optionally masks parities through MCP, dumps modified registers before side effects, may stall Storms, then dumps register arrays, special registers, memories, MCP scratch/register data, context memory, RSS, Big RAM, VFC, PHY, MCP hardware dump, static debug lines, and a final CRC section. Cleanup unstalls Storms, clears parity status, and unmasks parities when needed.

Idle check flow uses metadata sections from the firmware debug arrays. `qed_idle_chk_dump()` iterates condition headers, evaluates mode predicates through `qed_is_mode_match()`, and calls `qed_idle_chk_dump_rule_entries()`. Each rule reads condition registers, runs the selected `cond_arr[]` predicate, and emits failure data plus optional info registers through `qed_idle_chk_dump_failure()`.

MCP trace flow reads trace data location from MCP scratchpad, validates signatures, may halt/resume MCP for consistency, writes trace data and metadata sections, and reads metadata from NVRAM via `qed_find_nvram_image()` and `qed_nvram_read()`. If metadata cannot be read because MCP/NVRAM access fails, binary data can still be returned without formatting.

FIFO and protection override dumps read bounded hardware FIFOs/windows into sections whose sizes are backfilled after collection. Their parsers decode bitfields into human-readable records. Firmware asserts read Storm FW info and per-Storm assert ring/list sections. ILT dumping walks `p_hwfn->p_cxt_mngr` ILT metadata, descriptors, page IDs, and page memory, with truncation accounting through full and actual dump size parameters.

`qed_dbg_all_data()` serializes a multi-feature regdump under `qed_dbg_lock`. It iterates engines, emits two idle checks, REG FIFO, IGU FIFO, protection override, FW asserts, optional ILT, and GRC per engine, then common MCP trace and selected NVM images. Each feature is prefixed with a packed regdump header from `qed_calc_regdump_header()`.

## Dependencies

- Linux facilities: `module.h`, `vmalloc.h`, `crc32.h`, `memcpy`, `memset`, `strcpy`, `strscpy`, `snprintf`, `sprintf`, `vmalloc`, `vzalloc`, `vfree`, `kzalloc_obj`, `kfree`, `mutex`, and `msleep`.
- QED internal headers: `qed.h`, `qed_cxt.h`, `qed_hsi.h`, `qed_dbg_hsi.h`, `qed_hw.h`, `qed_mcp.h`, and `qed_reg_addr.h`.
- Hardware access helpers and macros from included headers: `qed_rd()`, `qed_wr()`, `qed_dmae_grc2host()`, `qed_ptt_acquire()`, `qed_ptt_release()`, `qed_fid_pretend()`, `qed_port_pretend()`, `qed_port_fid_pretend()`, `GET_FIELD()`, `SET_FIELD()`, `FIELD_VALUE()`, `BIT()`, `QED_IS_K2()`, `QED_IS_BB_B0()`, `QED_IS_CMT()`, `QED_PATH_ID()`, and `for_each_hwfn()`.
- MCP and NVM interfaces: `qed_mcp_halt()`, `qed_mcp_resume()`, `qed_mcp_mask_parities()`, `qed_mcp_nvm_rd_cmd()`, `qed_mcp_get_nvm_image_att()`, and `qed_mcp_get_nvm_image()`.
- Context manager data: `p_hwfn->p_cxt_mngr`, ILT client config, connection counts, task counts, page descriptors, and helper functions such as `qed_get_cdut_num_pf_init_pages()`.

## Integration Points

- The header `qed_debug.h` exposes the stable external API for callers in the driver, debugfs, or diagnostics paths.
- Firmware debug metadata is the central contract: `qed_dbg_pf_init()` expects a firmware blob layout where debug values begin at the dword offset stored at the start of `cdev->firmware->data`.
- `qed_dbg_feature()` integrates with the device's selected debug engine through `cdev->engine_for_debug`; callers can switch it with `qed_set_debug_engine()`.
- `qed_dbg_all_data_size()` and `qed_dbg_all_data()` are paired: the size path decides whether to disable ILT dumping when the aggregate dump exceeds `REGDUMP_MAX_SIZE`, and the data path honors `cdev->disable_ilt_dump`.
- Printable output depends on parser metadata arrays such as parsing strings, attention names, and user-side debug arrays. When `cdev->dbg_bin_dump` is set, raw binary data is preserved.
- GRC parameters are persistent enough to be configured for a dump, but most paths reset non-persistent parameters to defaults after feature collection.

## Risks

- Hardware state changes are intentional but risky: GRC dumps can unreset blocks, mask/unmask parities, halt/resume MCP, stall/unstall Storms, clear parity status, and manipulate debug bus state.
- Many routines rely on firmware debug arrays being present and structurally valid. Corrupt mode trees, rule arrays, section headers, or parsing strings can cause parse failures; only some paths have explicit recursion, bounds, and section checks.
- Size calculation and dumping often run as two separate passes. Hardware FIFO contents and MCP trace contents can change between passes, so max-size reservations and backfilled sizes are used where exact pre-sizing is impossible.
- ILT dumping copies kernel virtual memory descriptors and page memory, with truncation logic based on dword buffer sizes. Buffer-size accounting is complex and has a large maximum cap.
- `qed_dbg_feature_size()` returns zero on non-OK status, while `qed_dbg_dump()` treats `DBG_STATUS_NVRAM_GET_IMAGE_FAILED` specially for MCP trace; callers must handle zero or partial diagnostic features.
- `qed_dbg_all_data()` sets `cdev->dbg_bin_dump` and uses a global mutex, but failures inside feature collection mostly log and continue, producing partial aggregate dumps.
- Endianness handling differs by source: NVM images are converted to big endian except `QED_NVM_IMAGE_NVM_META`, while parser helpers assume little-endian host and specific buffer byte order in MCP trace parsing.

## Test and Build Signals

- Compile coverage must include this file with all referenced QED HSI/debug structs and register constants, because many structure sizes and bitfields are used directly in macros.
- Runtime smoke signals are return values from the public APIs: `0` from `qed_dbg_*()` wrappers on success, negative errno from public wrappers on acquisition/dump failures, and `enum dbg_status` internally.
- Feature size APIs are expected to return nonzero sizes when metadata is initialized and hardware access succeeds; zero usually indicates missing debug arrays, failed PTT acquisition, unsupported chip/state, or oversize feature suppression.
- Logs from `DP_NOTICE`, `DP_VERBOSE`, and `DP_ERR` are important diagnostic signals for MCP halt/resume failure, parity mask failure, DMAE fallback, invalid data signatures, missing metadata, oversized dumps, and per-feature collection failures.
- There are no local unit tests in this source file. Practical validation requires building the QED driver and exercising debug dump paths against supported BB/K2 hardware or a test environment that supplies firmware debug arrays and hardware register access.
