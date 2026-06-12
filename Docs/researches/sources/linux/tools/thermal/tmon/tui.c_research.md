# Research: sources/linux/tools/thermal/tmon/tui.c

## Purpose
This file implements TMON's ncurses/panel text UI. It draws thermal zones, trip points, cooling devices, live temperature bars, PID/control status, a status bar, and a popup dialogue for changing cooling-device states or target temperature.

## Important APIs/Data Structures
Public functions include `initialize_curses()`, `setup_windows()`, `close_windows()`, `resize_handler()`, `show_title_bar()`, `show_sensors_w()`, `show_cooling_device()`, `show_data_w()`, `show_control_w()`, `show_dialogue()`, `write_status_bar()`, `write_dialogue_win()`, `handle_tui_events()`, and `disable_tui()`. Static UI state includes ncurses `WINDOW *` objects, panel pointers, `status_bar_slots`, screen dimensions, and `tui_disabled`.

## Control Flow
`setup_windows()` sizes subwindows from discovered `ptdata`, creates panel layering for the data and dialogue windows, initializes status slots, and refreshes the screen. Render functions erase a window, print labels/data from `ptdata`, `trec`, and `p_param`, draw borders, and refresh. `handle_tui_events()` runs in a thread, locks `input_lock`, toggles the dialogue panel on TAB, handles `q`/`Q`, and dispatches dialogue input. `handle_input_val()` updates either `p_param.t_target` or a cooling-device `cur_state` sysfs file.

## Dependencies
The implementation depends on ncurses, panel, pthreads, syslog, and TMON globals from `tmon.h`. It uses sysfs writes through `sysfs_set_ulong()` and control state through `get_ctrl_state()`.

## Integration Points
The main loop calls render functions after `update_thermal_data()`. The input thread updates global `dialogue_on` and PID target state used by controller code. `resize_handler()` is installed by `tmon.c` for SIGWINCH and rebuilds all windows.

## Risks
Layout assumes enough terminal width and maps thermal-zone columns by instance ID, so sparse/high zone IDs can push rendering off-screen. Several drawing calls use raw temperatures as horizontal lengths without clamping to `MAX_DISP_TEMP`, risking overflow on abnormal sensor values. `close_panel()` and `close_window()` null local copies only, so static pointers can remain stale after deletion; callers rely on rebuilding soon after. `handle_input_val()` does not validate cooling-device state against `max_state`.

## Test/Build Signals
Build requires ncurses and panel. Runtime checks should cover small terminals, SIGWINCH resize, TAB dialogue toggle, invalid target temperature rejection, cooling-device state updates, daemon mode with `disable_tui()`, and display behavior on systems with multiple or sparse thermal zones.
