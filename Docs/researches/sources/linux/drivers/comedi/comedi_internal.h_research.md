# Research: sources/linux/drivers/comedi/comedi_internal.h

## Purpose
This header declares internal Comedi core interfaces shared across the subsystem's core source files. It is the contract between buffer management, file operations, driver attach/detach logic, and optional proc support.

## Important APIs/Data Structures
- Forward declarations cover `comedi_device`, `comedi_subdevice`, `comedi_buf_map`, `comedi_devconfig`, `comedi_insn`, and `comedi_rangeinfo`.
- Buffer-management declarations expose allocation, reset, mmap-map lifetime, direct access, and producer/consumer accounting helpers.
- Lifecycle declarations include `comedi_alloc_board_minor()`, `comedi_release_hardware_device()`, `comedi_alloc_subdevice_minor()`, `comedi_free_subdevice_minor()`, `comedi_device_attach()`, `comedi_device_detach()`, and `comedi_device_cancel_all()`.
- Externs `comedi_default_buf_size_kb` and `comedi_default_buf_maxsize_kb` connect Kconfig/module-parameter defaults to the rest of the core.

## Control Flow
- The header itself has no executable flow, but it segments the subsystem into a few major internal flows:
  - board/subdevice node allocation,
  - async buffer lifecycle and data movement,
  - command/event cancellation,
  - and low-level driver attach/detach orchestration.
- `CONFIG_PROC_FS` switches between real proc hooks and inline no-op stubs.

## Dependencies
- Minimal type dependencies from `<linux/compiler.h>` and `<linux/types.h>`.
- Semantic dependency on matching definitions in `comedi_buf.c`, `comedi_fops.c`, `drivers.c`, and optionally `proc.c`.

## Integration Points
- Serves as the internal boundary for the core Comedi implementation rather than a public API header.
- Lets separate compilation units share async-buffer and device-lifecycle primitives without exposing them to external drivers directly.

## Risks
- Because this header centralizes many internal declarations, prototype drift against implementations would have subsystem-wide impact.
- The mix of low-level buffer helpers and high-level device lifecycle hooks shows tight internal coupling, which can make refactoring harder.

## Test/Build Signals
- `#ifdef CONFIG_PROC_FS` provides a clear compile-time switch for optional proc support.
- The extern declarations for default buffer sizes signal that runtime defaults are expected to be configurable and consumed across multiple source files.
