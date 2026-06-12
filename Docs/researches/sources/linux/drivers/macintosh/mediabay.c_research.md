# Research: sources/linux/drivers/macintosh/mediabay.c

## Purpose
`mediabay.c` controls hot-pluggable media bays on older PowerBooks. It detects bay contents, sequences power/reset/bus-enable operations, and notifies MacIO child drivers about bay content changes.

## Important APIs/Data Structures
- `struct mb_ops` abstracts Ohare, Heathrow, and KeyLargo register differences.
- `struct media_bay_info` stores MMIO base, content/state, timers, MacIO device, locking, and sleep state.
- State values `mb_empty` through `mb_powering_down` implement the power/reset state machine.
- Exported helpers `check_media_bay()`, `lock_media_bay()`, and `unlock_media_bay()` are used by bay child drivers.
- `media_bay_driver` is a `macio_driver` matching three media-bay compatible strings.

## Control Flow
Init clears the fixed bay array and registers the MacIO driver on PowerMac. Probe requests resources, maps the containing MacIO register area, selects chip-specific ops from the OF match, powers down, samples current content, stores driver data, and starts a polling kthread for the first bay. The kthread locks each active bay every 25 ms, polls stable content changes, runs the staged power/reset state machine, and broadcasts `mediabay_event` callbacks to child MacIO drivers when the bay becomes ready or empty. Suspend powers down and blocks polling; resume tries to restore the previous content if unchanged.

## Dependencies
The driver depends on MacIO bus/resource APIs, PowerMac feature register definitions for Ohare/Heathrow/KeyLargo, OF matching, PMU/ADB headers, mutexes, and kthreads.

## Integration Points
MacIO child drivers query current bay state through `check_media_bay()` and receive `mediabay_event()` callbacks through their `macio_driver`. The MacIO bus initially creates media-bay child devices; this driver controls when those children should treat hardware as present.

## Risks
There is a fixed maximum of two bays and no removal path. The kthread return value is ignored, so failure to start polling is not propagated. Content detection is polling-based due to interrupt issues. The exported lock helpers set a `user_lock` flag that can make misuse visible only as lock imbalance.

## Test/Build Signals
Build requires PowerMac/MacIO media bay constants. Runtime signals include `mediabayN: Registered ...`, content change logs, child driver hotplug callbacks, stable suspend/resume behavior, and correct `check_media_bay()` values for floppy/ATA/empty states.
