# Research: sources/linux/drivers/hwtracing/stm/console.c

## Purpose
This file implements an STM source that forwards kernel console messages to a linked STM device.

## Important APIs/data structures
`struct stm_console` embeds `struct stm_source_data` and `struct console`. The source is named `console`, uses one channel, and provides link/unlink callbacks.

## Control flow
Module init registers an STM source device. When linked, `stm_console_link()` initializes and registers a console named `stm_console` with `CON_PRINTBUFFER`, causing buffered and future console output to call `stm_console_write()`. Writes forward data through `stm_source_write()`. Unlink unregisters the console; module exit unregisters the STM source.

## Dependencies
The file depends on Linux console APIs and STM source registration/write APIs.

## Integration points
STM core creates the `stm_source` class device. Users link this source to an STM device through the `stm_source_link` sysfs attribute, which triggers console registration.

## Risks
Console callbacks can run in sensitive contexts, so `stm_source_write()` and downstream STM drivers must tolerate low-latency paths. `CON_PRINTBUFFER` may emit a burst of existing logs on link.

## Test/build signals
Build requires STM source APIs. Runtime signals include a `console` source device, successful link to an STM device, registered `stm_console`, and console traffic visible in the trace stream.
