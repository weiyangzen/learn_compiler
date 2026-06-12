# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_debug.h

## Purpose

`qed_debug.h` declares the public debug collection interface for the QED NIC driver. It gives other driver components a compact feature enum, dump and size entry points for each supported diagnostic feature, aggregate dump APIs, debug-engine selection helpers, and PF lifecycle hooks for initializing and releasing debug support.

The header intentionally avoids implementation detail. It forward declares `struct qed_dev` and `struct qed_hwfn`, uses simple `void *buffer` plus byte/dword count arguments, and leaves binary layout, formatting, hardware access, and firmware metadata handling to `qed_debug.c`.

## Important APIs and Data Structures

- `enum qed_dbg_features` is the feature selector used by generic APIs and the implementation lookup table. Values are `DBG_FEATURE_GRC`, `DBG_FEATURE_IDLE_CHK`, `DBG_FEATURE_MCP_TRACE`, `DBG_FEATURE_REG_FIFO`, `DBG_FEATURE_IGU_FIFO`, `DBG_FEATURE_PROTECTION_OVERRIDE`, `DBG_FEATURE_FW_ASSERTS`, `DBG_FEATURE_ILT`, and `DBG_FEATURE_NUM`.
- Per-feature dump APIs accept `struct qed_dev *cdev`, a caller-provided `buffer`, and `u32 *num_dumped_bytes`: `qed_dbg_grc()`, `qed_dbg_idle_chk()`, `qed_dbg_reg_fifo()`, `qed_dbg_igu_fifo()`, `qed_dbg_protection_override()`, `qed_dbg_fw_asserts()`, `qed_dbg_ilt()`, and `qed_dbg_mcp_trace()`.
- Per-feature size APIs return an `int` byte count: `qed_dbg_grc_size()`, `qed_dbg_idle_chk_size()`, `qed_dbg_reg_fifo_size()`, `qed_dbg_igu_fifo_size()`, `qed_dbg_protection_override_size()`, `qed_dbg_fw_asserts_size()`, `qed_dbg_ilt_size()`, and `qed_dbg_mcp_trace_size()`.
- Aggregate APIs are `qed_dbg_all_data_size()` and `qed_dbg_all_data()`, with `qed_dbg_phy_size()` providing a size helper for PHY-related aggregate output.
- Generic APIs are `qed_dbg_feature()` and `qed_dbg_feature_size()`, which take an `enum qed_dbg_features` selector.
- Engine and lifecycle helpers are `qed_get_debug_engine()`, `qed_set_debug_engine()`, `qed_dbg_pf_init()`, and `qed_dbg_pf_exit()`.

## Control Flow

Callers normally ask a `*_size()` function for the required buffer size, allocate or provide a buffer, then call the matching `qed_dbg_*()` function. The implementation fills `num_dumped_bytes` with the actual number of bytes copied to the caller buffer.

Generic callers can use `qed_dbg_feature_size(cdev, feature)` followed by `qed_dbg_feature(cdev, buffer, feature, &num_dumped_bytes)`. Named wrappers in `qed_debug.c` are thin adapters around this generic path for every feature except aggregate and NVM-image pieces.

For full device diagnostics, callers use `qed_dbg_all_data_size()` and `qed_dbg_all_data()`. That path serializes multiple feature dumps and NVM images with per-feature headers.

PF initialization and teardown are explicit. `qed_dbg_pf_init()` prepares firmware debug metadata pointers for each hardware function and selects the default debug engine. `qed_dbg_pf_exit()` releases feature dump buffers that may remain allocated after debug use.

## Dependencies

- The header depends on QED core type definitions being available to compilation units that include it, but only forward declares `struct qed_dev` and `struct qed_hwfn`.
- It uses fixed-width kernel integer types such as `u8`, `u32`, and normal `int`, so includers must already be in the kernel/QED include environment where these are defined.
- The declared APIs depend on `qed_debug.c` for implementation and on firmware debug metadata, PTT access, hardware register access, MCP/NVRAM calls, and context-manager state at runtime.

## Integration Points

- Driver debugfs, ethtool dump, or internal diagnostic callers can include this header to collect named debug features without depending on the internal dump implementation.
- `enum qed_dbg_features` must stay aligned with `qed_features_lookup[]` in `qed_debug.c`; the implementation indexes that lookup table directly by enum value.
- The lifecycle hooks integrate with PF setup and teardown. If `qed_dbg_pf_init()` has not populated debug binary arrays, many feature size or dump calls in the implementation fail with a debug-array-not-set status that is converted to a public error.
- Engine helpers expose `cdev->engine_for_debug` indirectly, allowing callers to select which hardware function/engine a feature dump targets.

## Risks

- The header does not encode buffer ownership or required size in types. Callers must correctly pair size and dump calls and pass a large enough writable buffer.
- Most APIs return `int`, but the implementation internally uses `enum dbg_status` and maps many failures to `-EINVAL`; detailed status can be lost at the public boundary.
- `enum qed_dbg_features` is an ABI-like internal contract with the implementation table. Reordering or inserting enum values without updating `qed_features_lookup[]` would dispatch the wrong feature.
- `qed_set_debug_engine()` accepts `int engine_number`; range validation is not expressed in the header, so callers must avoid selecting an invalid engine.
- Aggregate dump sizing can differ from actual runtime data if hardware state changes, so callers should treat `num_dumped_bytes` as authoritative after collection.

## Test and Build Signals

- A successful build signal is that all prototypes in this header match definitions in `qed_debug.c`; mismatches would be caught by normal kernel compilation.
- Basic runtime validation should call `qed_dbg_pf_init()` before any feature collection, verify nonzero sizes for supported features, then confirm dump APIs return `0` and set `num_dumped_bytes`.
- Engine selection should be tested on single-engine and CMT devices: `qed_get_debug_engine()` should reflect `qed_set_debug_engine()`, and per-engine dumps should target the selected hardware function.
- Teardown validation should call `qed_dbg_pf_exit()` after feature use and ensure repeated init/use/exit cycles do not leak feature buffers.
