# Research: sources/linux/io_uring/mock_file.c

## Purpose
This file implements a testing-only misc device, `io_uring_mock`, that can create anonymous mock files and exercise io_uring command, registered-buffer, poll, NOWAIT, and delayed read/write edge cases.

## Important APIs/Data Structures
Important structures are `io_mock_file`, which stores file size, optional read/write delay, pollability, and wait queue, and `io_mock_iocb`, which represents delayed kiocb completion through an hrtimer. Important functions include `iou_mock_mgr_cmd()`, `io_create_mock_file()`, `io_probe_mock()`, `io_mock_cmd()`, `io_cmd_copy_regbuf()`, read/write iter callbacks, poll, release, and module init/exit.

## Control Flow
The misc device accepts uring commands from privileged callers. Probe copies out feature bits. Create validates a user `io_uring_mock_create`, taints the kernel as test, allocates a mock file object, creates an anonymous inode file, sets file mode bits, returns the fd, and publishes it. Mock file reads zero-fill, writes advance the iterator, and optional delays queue hrtimer completion. The copy-regbuf command imports fixed vectors and copies data between a registered buffer iterator and a userspace buffer.

## Dependencies
The file depends on miscdevice, anon inode, hrtimer, poll, io_uring command APIs, io_uring type definitions, and `uapi/linux/io_uring/mock_file.h`.

## Integration Points
It exposes `.uring_cmd` on both the manager device and created mock files. Created files can be used by io_uring read/write/poll paths, including registered-buffer command import.

## Risks
This is test-only but still touches fd creation and userspace copies. Capability gating on manager commands is essential. Delayed I/O relies on `iocb->private` and hrtimer completion; cancellation semantics are not visible in this file. Size and delay limits prevent excessive resource usage.

## Test/Build Signals
Build requires the mock-file UAPI and uring command support. Runtime signals include misc device registration, CAP_SYS_ADMIN enforcement, feature probe output, created fd behavior, poll readiness, NOWAIT file mode, delayed `-EIOCBQUEUED` completions, and registered-buffer copy results.
