# Research: sources/linux/kernel/bpf/stream.c

## Purpose
This file implements per-program BPF stdout/stderr streams and staged stream output. It lets BPF kfuncs append formatted text or stack traces to a bounded in-kernel log and lets userspace read that output through `bpf_prog_stream_read()`.

## Important APIs and Data Structures
`struct bpf_stream_elem` entries hold linked-list nodes, total length, consumed length, and string data. `struct bpf_stream` contains an atomic capacity counter, lockless producer list, mutex-protected read backlog, and backlog head/tail pointers. Public entry points include `bpf_prog_stream_read()`, `bpf_stream_vprintk()`, `bpf_stream_print_stack()`, `bpf_prog_stream_init()`, `bpf_prog_stream_free()`, `bpf_stream_stage_init()`, `bpf_stream_stage_free()`, `bpf_stream_stage_printk()`, `bpf_stream_stage_commit()`, and `bpf_stream_stage_dump_stack()`.

## Control Flow
Direct writes allocate a bounded `bpf_stream_elem`, copy string data, reserve stream capacity, and push onto a lockless list. Reads take the stream mutex, move the lockless list into FIFO backlog order, copy bytes to userspace across element boundaries, preserve partial consumption on `copy_to_user()` failure, and release capacity/free elements after full consumption. Staged output accumulates private elements in a `bpf_stream_stage`, counts total length, then reserves capacity and batch-adds the staged list to the target stream. Stack dumping prints a header, walks the BPF/kernel stack, enriches BPF program IPs with file/line data when available, and appends each frame to the stage.

## Dependencies
The file depends on BPF core program and aux structures, `bpf_bprintf` formatting buffers, `bpf_mem_alloc` no-lock allocation/free helpers, lockless `llist` APIs, mutexes, atomics, user-copy APIs, current task credentials, architecture BPF stack walking, BPF ksym lookup, and BPF program file/line metadata.

## Integration Points
`rqspinlock.c` uses staged stream helpers to report resilient lock violations. BPF programs can call `bpf_stream_vprintk()` and `bpf_stream_print_stack()` kfuncs for stdout or stderr streams. Program lifecycle code is expected to call `bpf_prog_stream_init()` and `bpf_prog_stream_free()` for each `struct bpf_prog`. Userspace consumers read a selected stream through `bpf_prog_stream_read()`.

## Risks
Capacity accounting must match element lifetime: direct writes release capacity only after readers fully consume elements, while staged commits reserve capacity for the aggregate staged length. Failed staged commits leave the stage owner responsible for freeing staged elements. Partial reads must not lose bytes on `copy_to_user()` errors, so `consumed_len` rollback is important. `bpf_stream_vprintk()` trusts formatting preparation to validate argument layout and rejects unaligned or oversized varargs. Stack dump enrichment depends on RCU-protected program symbol lookup and may fall back to plain symbols.

## Test and Build Signals
Build signals include BPF kfunc support, bprintf buffers, architecture stack-walk support, and program file/line lookup APIs. Runtime tests should cover invalid stream IDs, capacity exhaustion returning `-ENOSPC`, direct and staged FIFO ordering, partial reads across element boundaries, `copy_to_user()` fault rollback, program stream init/free cleanup, `bpf_stream_vprintk()` vararg validation, and stack dumps containing header and call trace text.
