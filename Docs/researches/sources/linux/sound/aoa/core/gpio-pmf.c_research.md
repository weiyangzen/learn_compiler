# Research: sources/linux/sound/aoa/core/gpio-pmf.c

## Purpose
Implements an AOA GPIO backend using Power Management Functions (PMF) for mute/reset and jack notifications.

## Important APIs/Data Structures
Exports `pmf_gpio_methods`, with PMF-backed methods for amps, outputs, hardware reset, notifications, and detect status.

## Control Flow
Methods call named PMF functions from the runtime device node. Notification setup attaches PMF IRQ clients that schedule work for registered callbacks. Detect queries invoke PMF getters and normalize plugin state.

## Dependencies
Depends on PMF APIs, device-tree nodes, delayed work/mutexes, and AOA GPIO structures.

## Integration Points
Used by layout/fabric code on machines whose audio GPIO operations are exposed through PMF rather than direct feature calls.

## Risks
PMF function names and availability vary by machine; missing functions degrade control or detection. Callback scheduling and teardown must stay synchronized with notification ownership.

## Test/Build Signals
Runtime signals include successful PMF init, output mute/reset changes, jack event callbacks, and correct detect return values.
