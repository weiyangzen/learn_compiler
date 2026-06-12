# Research: sources/linux/drivers/media/pci/cobalt/cobalt-irq.h

## Purpose
Declares Cobalt interrupt entry points and diagnostic logging.

## Important APIs/Data Structures
Exports the MSI hard IRQ handler `cobalt_irq_handler`, deferred work handler `cobalt_irq_work_handler`, and `cobalt_irq_log_status`.

## Control Flow
No executable flow exists in this header. The hard IRQ is registered in PCI setup, the work handler is bound to a workqueue during probe, and log status is called from the V4L2 ioctl path.

## Dependencies
Includes Linux interrupt declarations and assumes `struct cobalt`/`struct work_struct` are visible to including files.

## Integration Points
Connects `cobalt-driver.c` PCI setup and workqueue initialization with `cobalt-irq.c`, and connects `cobalt-v4l2.c` diagnostics to IRQ counters.

## Risks
The header lacks include guards. With only prototypes this is benign, but future definitions would need protection.

## Test/Build Signals
Compilation and link resolution of IRQ functions from `cobalt-driver.c` and `cobalt-v4l2.c` validate the interface.
