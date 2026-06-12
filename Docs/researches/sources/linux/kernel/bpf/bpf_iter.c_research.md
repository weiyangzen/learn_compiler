# Research: sources/linux/kernel/bpf/bpf_iter.c

## Purpose
`bpf_iter.c` implements the BPF iterator framework. It registers iterator targets, attaches iterator programs to links, exposes iterator file descriptors backed by seq_file operations, runs BPF iterator programs during reads, and provides generic callback helpers such as `bpf_for_each_map_elem`, `bpf_loop`, and numeric iterator kfuncs.

## Important APIs/Data Structures
- `struct bpf_iter_target_info`: registered target metadata and cached attach BTF ID.
- `struct bpf_iter_link`: a `bpf_link` plus target info and attach aux data.
- `struct bpf_iter_priv_data`: per-open seq_file state, including program, session ID, sequence number, stop state, and target private data.
- Target APIs: `bpf_iter_reg_target()`, `bpf_iter_unreg_target()`, `bpf_iter_prog_supported()`, and `bpf_iter_get_func_proto()`.
- Link/file APIs: `bpf_iter_link_attach()`, `bpf_iter_new_fd()`, `prepare_seq_file()`, `bpf_iter_get_info()`, and `bpf_iter_run_prog()`.
- File ops: `bpf_iter_fops` with custom `bpf_seq_read()`.
- Helpers/kfuncs: `bpf_for_each_map_elem`, `bpf_loop`, `bpf_iter_num_new()`, `bpf_iter_num_next()`, and `bpf_iter_num_destroy()`.

## Control Flow
Targets register static `bpf_iter_reg` descriptors. Program load support checks that the attach function name starts with the iterator prefix and matches a registered target, then initializes context argument metadata. Link attachment parses optional target-specific info, finds the cached target by BTF ID, rejects sleepable programs for non-resched targets, initializes a `BPF_LINK_TYPE_ITER`, and calls target attach hooks.

Opening or creating an iterator fd prepares a seq_file with combined generic and target-private state, initializes target private data, pins the current program, and stores the target private pointer in `seq->private`. Reads use `bpf_seq_read()`, which drives `seq_ops` start/show/next/stop, runs BPF programs via target `show`/`stop`, handles overflow and skipped objects, and copies buffered output to userspace.

## Dependencies
- BPF link, program, verifier, BTF attach, and run context infrastructure.
- Linux seq_file, anon inode, file descriptor, mutex, RCU, and copy-to-user APIs.
- Target-specific iterator providers through `struct bpf_iter_reg` and `struct bpf_iter_seq_info`.

## Integration Points
- Built under `CONFIG_BPF_SYSCALL`.
- Array maps and other map/task/prog/link iterators provide `iter_seq_info` or register targets consumed here.
- BPF helpers expose map iteration and bounded loops to programs.
- Numeric iterator kfuncs provide in-program range iteration state.

## Risks
- Link replacement and seq_file open/read paths rely on `link_mutex` and program refcounts to avoid use-after-free.
- `bpf_seq_read()` is custom and must correctly handle overflow, skipped objects, stop callbacks, and rescheduling.
- Sleepable iterator programs are only safe for targets advertising `BPF_ITER_RESCHED`.
- The inspected snapshot contains a stray `}` after `iter_open()` and a duplicated `init_seq_meta()` call, which are build or behavior risks.

## Test/Build Signals
- Build with BPF syscall and iterator target objects.
- Tests should cover target registration/unregistration, unsupported attach names, link attach/update/fdinfo/link info, iterator fd reads with overflow and stop callbacks, sleepable target restrictions, `bpf_for_each_map_elem`, `bpf_loop` bounds/flags, and numeric iterator edge cases.
