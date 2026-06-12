# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_init_ops.h

## Purpose
`qed_init_ops.h` declares the QED firmware init operation interface. It exposes IRO initialization, init script execution, runtime register array allocation/free, runtime value storage, aggregate storage, and GTT window initialization.

## Important APIs and Data Structures
- `qed_init_iro_array(struct qed_dev *cdev)` initializes the device's IRO lookup table pointer.
- `qed_init_run(struct qed_hwfn *p_hwfn, struct qed_ptt *p_ptt, int phase, int phase_id, int modes)` executes firmware init operations matching a phase and mode set.
- `qed_init_alloc` and `qed_init_free` manage per-hwfn runtime init arrays.
- `qed_init_store_rt_reg` and `qed_init_store_rt_agg` store generated values before init execution.
- `STORE_RT_REG`, `OVERWRITE_RT_REG`, and `STORE_RT_REG_AGG` are the macros used by init helper code to populate the runtime array.
- `qed_gtt_init` configures global GTT/PXP windows.

## Control Flow
This header defines the external sequencing expected by the implementation: initialize firmware data and IRO data, allocate runtime arrays for PFs, store runtime register values from subsystem-specific init helpers, execute `qed_init_run` for each phase, and free arrays during teardown. Aggregate stores reinterpret the input object as dwords, so callers pass firmware-layout structs or DMA addresses that match runtime register width.

## Dependencies
The header includes Linux types and slab support plus `qed.h`. It forward-references `struct qed_ptt` through included headers and assumes QED firmware init structures are available to implementation files through `qed_hsi.h`.

## Integration Points
`qed_init_fw_funcs.c`, `qed_int.c`, and other initialization modules use the `STORE_RT_REG` macros to queue runtime register writes. The main device initialization flow calls `qed_init_run` with PTT context and phase information. `qed_hw.h` also declares `qed_gtt_init`, so this header overlaps intentionally with hardware access setup.

## Risks
The macros hide side effects on the runtime array, so invalid offsets become runtime log errors rather than compile-time failures. `STORE_RT_REG_AGG` casts arbitrary values to `u32 *`; callers must only pass objects with appropriate layout and lifetime. The header does not encode PF-only restrictions, so callers must rely on implementation behavior.

## Test and Build Signals
Compile-time signals are successful inclusion by init, interrupt, and firmware helper modules without circular declaration errors. Runtime validation is indirect through successful hardware init phases and absence of runtime-array bounds diagnostics.
