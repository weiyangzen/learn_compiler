# Research: sources/linux/arch/powerpc/platforms/powermac/udbg_adb.c

## Purpose
This file layers ADB keyboard polling and optional BootX text output onto the early PowerMac `udbg` debug console. It is meant to augment an existing low-level debugger backend rather than replace the entire console stack.

## Important APIs/Data Structures
- `udbg_adb_init_early()`: opportunistically enables BootX text output very early.
- `udbg_adb_init()`: captures previous `udbg` callbacks, installs ADB-aware wrappers, and detects an ADB keyboard/controller.
- `udbg_adb_getc()`, `udbg_adb_getc_poll()`, and `udbg_adb_putc()`: wrapper callbacks exported through global `udbg_*` function pointers.
- `udbg_adb_poll()`: dispatches to `pmu_poll_adb()` or `cuda_poll()` depending on the detected input source.
- BootX keyboard translation tables `xmon_keytab` and `xmon_shift_keytab`.
- State variables: `input_type`, `udbg_adb_use_btext`, `xmon_wants_key`, and `xmon_adb_keycode`.

## Control Flow
- `udbg_adb_init_early()` checks for a BootX display and, if present, immediately redirects `udbg_putc` to the wrapper so text can appear before full input setup.
- `udbg_adb_init()`:
  - Saves the currently installed `udbg` callbacks.
  - Replaces them with wrapper functions.
  - Optionally enables BootX text output.
  - Scans the device tree for a `keyboard` node whose parent is of type `adb`.
  - Detects whether PMU or CUDA should be used for ADB polling.
  - Returns `-ENODEV` if no suitable keyboard/controller is found, while preserving any output redirection already installed.
- Input handling:
  - `udbg_adb_getc_poll()` always services the low-level ADB controller to avoid timeouts, then falls back to the previous poll callback.
  - `udbg_adb_getc()` uses a local BootX-based input loop when enabled; otherwise it delegates to the previous backend.
  - `udbg_adb_local_getc()` flashes a cursor, polls for ADB keycodes, tracks shift-key state, filters key-up transitions, and translates ADB scan codes into ASCII for xmon.
- Output handling mirrors text to BootX and then forwards bytes to the previous `udbg_putc` if one exists.

## Dependencies
- ADB controller support from PMU and CUDA, BootX text routines, the OF device tree, and the architecture `udbg` interface.
- Xmon-related globals for keyboard injection.
- Optional BootX console support under `CONFIG_BOOTX_TEXT`.

## Integration Points
- Rebinds global early-debug hooks `udbg_putc`, `udbg_getc`, and `udbg_getc_poll`.
- Services ADB input for xmon and other early interactive debug users.
- Preserves chaining to the previously configured debugger backend instead of assuming sole ownership.

## Risks
- The wrapper intentionally stays installed even when keyboard detection fails, which is useful for output but can complicate reasoning about active input paths.
- Input translation is table-driven and only handles a subset of ADB keyboard semantics needed by early debugging.
- Because it piggybacks on existing callbacks, misordering initialization with other `udbg` backends can produce subtle console behavior.

## Test/Build Signals
- PMU and CUDA paths are compiled conditionally with `CONFIG_ADB_PMU` and `CONFIG_ADB_CUDA`.
- BootX text paths are gated by `CONFIG_BOOTX_TEXT`.
- Runtime success signals are visible early text output, non-blocking ADB polling, and translated keyboard input reaching xmon.

