# Research: sources/linux/include/linux/pwrseq/consumer.h

## Purpose
Declares the consumer-side generic power sequencing API.

## Important APIs/Data Structures
The opaque handle is `struct pwrseq_desc`. APIs are `pwrseq_get()`, `pwrseq_put()`, `devm_pwrseq_get()`, `pwrseq_power_on()`, and `pwrseq_power_off()`.

## Control Flow
Consumers acquire a descriptor for a named target, power it on and off through the sequencer, and release it. Without `CONFIG_POWER_SEQUENCING`, acquisition returns `ERR_PTR(-ENOSYS)` and power operations return `-ENOSYS`.

## Dependencies
Includes `linux/err.h` and references device objects.

## Integration Points
Device drivers that depend on ordered regulator/GPIO/clock/reset sequencing can use this API to avoid open-coding board-specific order.

## Risks
Consumers must treat power sequencing as optional if their hardware allows it and must balance get/put. Disabled stubs make probe deferral/error policy a caller decision.

## Test/Build Signals
Build with and without power sequencing; consumer probe tests should cover missing sequencer, managed cleanup, and on/off ordering.
