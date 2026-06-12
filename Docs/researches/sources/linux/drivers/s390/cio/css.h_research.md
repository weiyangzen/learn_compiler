# Research: sources/linux/drivers/s390/cio/css.h

## Purpose
Defines the public internal contract for the s390 Channel Subsystem layer. It describes path-grouping data, CSS drivers, CSS devices, subchannel iteration/evaluation, and slow-path scheduling.

## Important APIs/Data Structures
Constants define SPID/SNID path grouping functions and CSS measurement-buffer geometry. `enum css_eval_cond` selects conditional reprobe sets. `struct path_state`, `extended_cssid`, and `pgid` describe path grouping IDs. `struct css_driver` wraps Linux `device_driver` with subchannel callbacks. `struct channel_subsystem` stores CSS identity, channel paths, global PGID, measurement buffers, and the pseudo subchannel.

## Control Flow
This header provides declarations and small helpers such as `to_cssdriver()`, `to_css()`, `css_by_id()`, and `for_each_css`. Runtime behavior is implemented in `css.c`, with callers scheduling evaluation or registering CSS drivers through the declared functions.

## Dependencies
Includes Linux device/workqueue/wait/mutex/types and s390 CIO/CHPID/SCHID headers, plus local `cio.h`. It depends on the Linux driver core and s390 subchannel model.

## Integration Points
`chp.h` uses `css_by_id()` to find channel paths. `device.c` and `chsc_sch.c` register `css_driver` instances. `chsc.c` and `chp.c` call staged iteration and evaluation scheduling after path/CSS events.

## Risks
The inline CSS iterator and lookup are intentionally single-CSS placeholders. Any future multi-CSS support must revisit callers that assume `channel_subsystems[0]`. `css_driver` callbacks can run in interrupt or process contexts depending on callback type, so implementers must obey locking and sleep constraints.

## Test/Build Signals
Compile signals are successful integration with all CSS driver users. Runtime signals include correct modalias matching (`css:tX`), callback dispatch for probe/IRQ/events, and slow-path scheduling from CSS/CHP/CHSC events.
