# Research: sources/linux/drivers/comedi/comedi_fops.c

## Purpose
This is the Comedi core character-device implementation. It owns minor-number allocation, open/close state, ioctl dispatch, async command lifecycle, poll/read/write/mmap behavior, sysfs buffer controls, compat-ioctl translation, and module init/exit.

## Important APIs/Data Structures
- `struct comedi_file` stores per-open read/write subdevice selection and detach tracking.
- Global board and subdevice minor tables map Linux device minors back to `struct comedi_device` and `struct comedi_subdevice`.
- Core entry points: `comedi_open()`, `comedi_close()`, `comedi_unlocked_ioctl()`, `comedi_read()`, `comedi_write()`, `comedi_poll()`, and `comedi_mmap()`.
- Async state is managed through runflags such as `COMEDI_SRF_RUNNING`, `COMEDI_SRF_BUSY`, and `COMEDI_SRF_ERROR`.
- `do_cmd_ioctl()` sets up asynchronous commands; `do_become_nonbusy()` tears them down safely.

## Control Flow
- Module init registers the character-device region, `cdev`, class, legacy minors, and proc support.
- `comedi_open()` resolves the device from the minor table, takes a module reference on first open of an attached device, and initializes file-private subdevice pointers.
- `comedi_unlocked_ioctl()` special-cases `COMEDI_BUFINFO`, allows `COMEDI_DEVCONFIG` on unattached board minors, and otherwise dispatches through helpers for device info, subdevice info, buffer config, lock/cancel, commands, instruction lists, and subdevice selection.
- `do_cmd_ioctl()` validates the user command, copies the chanlist, runs `do_cmdtest`, resets the buffer, marks the subdevice busy/running, and starts the hardware command through `s->do_cmd`.
- `comedi_read()` and `comedi_write()` hold `attach_lock`, wait on async queues, move bytes through the Comedi buffer, and transition non-running commands back to idle when appropriate.
- `comedi_mmap()` exports the current async buffer map into user space while guarding against detach races and partial mappings.

## Dependencies
- Linux char-device, sysfs, VM, poll, signal/fasync, compat-ioctl, and uaccess APIs.
- Heavy internal coupling to `comedi_buf.c`, `range.c`, `drivers.c`, and low-level driver callbacks embedded in `struct comedi_subdevice` and `struct comedi_device`.

## Integration Points
- Exposes `/dev/comedi*` board and subdevice nodes and sysfs attributes for async buffer sizing.
- Bridges low-level driver async callbacks into user-visible wakeups and `SIGIO`.
- Runtime buffer defaults come from Kconfig-backed module parameters `comedi_default_buf_size_kb` and `comedi_default_buf_maxsize_kb`.

## Risks
- Async teardown is concurrency-heavy and split across `attach_lock`, `dev->mutex`, subdevice spinlocks, refcounts, and wait queues.
- The visible `comedi_event()` wrapper appears to recurse into itself instead of calling `_comedi_event()`, which would be catastrophic if this is the exact compiled source; at minimum it is a high-priority point to verify.
- Device detach handling relies on `detach_count` comparisons and revalidation after lock transitions, so subtle ordering bugs would affect read/write/mmap robustness.

## Test/Build Signals
- Exposes both native and `CONFIG_COMPAT` ioctl paths, expanding ABI surface that needs coverage.
- Module init creates legacy minors when requested, providing a simple bring-up signal.
- Many failure cases emit debug or error logs, especially for attach/detach, buffer resizing, and command setup.
