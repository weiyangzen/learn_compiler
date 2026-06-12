# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_ctrl.h

## Purpose
`s5p_mfc_ctrl.h` declares the MFC control-plane functions for firmware, hardware lifecycle, power-management transitions, reset, and instance lifecycle.

## Important APIs/Data Structures
The declared APIs are firmware management (`s5p_mfc_release_firmware`, `s5p_mfc_alloc_firmware`, `s5p_mfc_load_firmware`), hardware lifecycle (`s5p_mfc_init_hw`, `s5p_mfc_deinit_hw`, `s5p_mfc_reset`), PM transitions (`s5p_mfc_sleep`, `s5p_mfc_wakeup`), and context lifecycle (`s5p_mfc_open_mfc_inst`, `s5p_mfc_close_mfc_inst`). All APIs operate on `struct s5p_mfc_dev` and, for instance operations, `struct s5p_mfc_ctx`.

## Control Flow
The header itself has no flow; it gives `s5p_mfc.c`, `s5p_mfc_dec.c`, and other frontends access to `s5p_mfc_ctrl.c` implementations.

## Dependencies
It includes `s5p_mfc_common.h` for shared device and context type definitions.

## Integration Points
It is the public boundary for control functions used by probe/open/release/suspend/resume/watchdog handling and decode buffer request setup.

## Risks
These functions are called while clocks, mutexes, and context state are in specific states. Misordered calls can race firmware load/unload, attempt MMIO while powered off, or close an uninitialized firmware instance.

## Test/Build Signals
Build signals are prototype consistency with `s5p_mfc_ctrl.c`. Runtime signals are clean first-open initialization, last-release deinit, suspend/resume, and context open/close behavior.
