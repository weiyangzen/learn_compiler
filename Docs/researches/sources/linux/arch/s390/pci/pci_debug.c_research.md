# Research: sources/linux/arch/s390/pci/pci_debug.c

## Purpose
Provides zPCI debugging and observability hooks by registering s390 debug buffers and a per-device
debugfs interface for performance and software counters.

## Important APIs/Data Structures
Key objects are `pci_debug_msg_id`, `pci_debug_err_id`, the debugfs root dentry, and the per-device
`statistics` file backed by `debugfs_pci_perf_fops`. The main routines are `pci_perf_show()`,
`pci_perf_seq_write()`, `zpci_debug_init_device()`, `zpci_debug_exit_device()`, `zpci_debug_init()`,
and `zpci_debug_exit()`.

## Control Flow
Initialization creates two debug buffers and a top-level `pci` debugfs directory. Each device gets
its own directory, reads format the FMB fields and IOMMU software counters into a seq file, and
writes of `0` or `1` disable or enable FMB collection while holding `fmb_lock`.

## Dependencies
Depends on debugfs, seq_file, the s390 debug API in `asm/debug.h`, and zPCI DMA counter helpers from
`asm/pci_dma.h`. It also expects `struct zpci_dev` to carry FMB state, lock fields, and a debugfs
dentry slot.

## Integration Points
The rest of the zPCI stack integrates with this file by logging into the exported debug buffers and
by creating per-device debugfs nodes during device lifecycle management. Driver and operator
workflows use it for postmortem or live counter inspection rather than normal control-path logic.

## Risks
Main risks are stale per-device state when devices disappear, lock ordering around `fmb_lock` and
`dom_lock`, and partial formatting when hardware does not provide a valid FMB payload. The write
interface intentionally accepts a tiny command set, so unsupported values are silently ignored apart
from returning the byte count.

## Test/Build Signals
Build signals are the `__init` debug registration path and the exported `pci_debug_msg_id` and
`pci_debug_err_id` symbols. Runtime validation is mostly manual: debugfs presence, readable
statistics, and correct enable/disable transitions for FMB collection.
