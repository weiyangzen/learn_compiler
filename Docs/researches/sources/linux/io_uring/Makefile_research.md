# Research: sources/linux/io_uring/Makefile

## Purpose
The io_uring Makefile maps kernel config symbols to the io_uring object files that implement the core subsystem and optional features.

## Important APIs/Data Structures
The central assignment is `obj-$(CONFIG_IO_URING) += ...`, which pulls in the core implementation, operation definitions, resources, workers-facing helpers, file table, polling, registration, memory mapping, and operation handlers. Conditional lines add `io-wq.o`, futex, epoll, NAPI, networking, proc fdinfo, mock files, BPF filters, and BPF struct_ops.

## Control Flow
There is no runtime control flow. Kbuild evaluates config variables and compiles/link objects into the kernel or module as configured. `CONFIG_GCOV_PROFILE_URING` enables GCOV profiling for this directory.

## Dependencies
This file depends on Kbuild conventions and the Kconfig symbols `CONFIG_IO_URING`, `CONFIG_IO_WQ`, `CONFIG_FUTEX`, `CONFIG_EPOLL`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_NET`, `CONFIG_PROC_FS`, `CONFIG_IO_URING_MOCK_FILE`, `CONFIG_IO_URING_BPF`, and `CONFIG_IO_URING_BPF_OPS`.

## Integration Points
It connects feature declarations in `Kconfig` to source files such as `advise.c`, `cancel.c`, `eventfd.c`, `filetable.c`, `fs.c`, `futex.c`, `io-wq.c`, `bpf_filter.c`, and `bpf-ops.c`.

## Risks
Object ordering and duplicate entries matter for link coverage and build hygiene; `openclose.o` appears twice in the core list. Missing a conditional object causes unresolved symbols when headers expose real APIs under a config.

## Test/Build Signals
Successful kernel builds across config matrices are the signal. GCOV-enabled builds should set `GCOV_PROFILE := y` for this directory.
