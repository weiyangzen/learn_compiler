# Research: sources/linux/tools/testing/selftests/hid/progs/hid.c

## Purpose

`progs/hid.c` is the BPF object under test for the HID-BPF C selftests. It defines HID `struct_ops` callbacks, BPF syscall programs, an fentry probe, and a BPF workqueue map so userspace can validate the HID-BPF kernel API from `hid_bpf.c`.

## Important APIs/Data Structures

- `struct hid_bpf_ops` instances in `.struct_ops.link` sections expose callbacks for `hid_device_event`, `hid_rdesc_fixup`, `hid_hw_request`, and `hid_hw_output_report`.
- `struct hid_hw_request_syscall_args` is the test-run context used by syscall programs to call HID-BPF kfuncs.
- `callback_check` and `callback2_check` are global data variables observed by userspace through the skeleton.
- `current_file` is populated by the `fentry/hidraw_open` program and used to distinguish hidraw-originated requests from helper-originated recursion.
- `hmap` stores a `struct bpf_wq` element for delayed input injection.

## Control Flow

Input callbacks use `hid_bpf_get_data()` to access the report buffer, then mutate bytes or return alternate report sizes. `hid_first_event`, `hid_second_event`, `hid_change_report_id`, and the insert-order callbacks provide simple deterministic transformations. Syscall programs allocate a HID context by id, call `hid_bpf_hw_request()`, `hid_bpf_hw_output_report()`, or `hid_bpf_input_report()`, store the return code in the test context, and release the context.

Report descriptor fixup reads and rewrites the descriptor buffer, inserts an extra descriptor fragment at offset 73, and returns the new descriptor size. Raw-request and output-report callbacks either block with negative return values, forward to the underlying device while checking `current_file`, or test recursion prevention. Event multiplication uses either `hid_bpf_try_input_report()` inline or a BPF workqueue callback that allocates a fresh HID context and injects another input report.

## Dependencies

The program includes `hid_bpf_helpers.h` for local HID-BPF type definitions and weak kfunc declarations. It needs vmlinux BTF, BPF helper headers, HID-BPF kfuncs, struct_ops support, fentry support for `hidraw_open`, BPF workqueue support, and skeleton generation for userspace consumption.

## Integration Points

`hid_bpf.c` selectively autoloads these programs by symbol name and attaches the matching struct-ops map names. Userspace also calls the syscall programs through `bpf_prog_test_run_opts()` and reads global data through the generated `hid` skeleton. The report descriptor and byte transformations are tightly paired with assertions in `hid_bpf.c`.

## Risks

The file intentionally reuses kernel-internal contracts: callback prototypes, `source` identity, return-value semantics, and recursion prevention behavior. Any HID-BPF ABI change can require synchronized updates to this BPF program and the userspace assertions. Hard-coded descriptor offsets, report sizes, and byte expectations are brittle but useful for precise regression detection.

## Test/Build Signals

Build signals include successful BPF compilation, BTF-compatible skeleton generation, and libbpf loading without verifier rejection. Runtime signals come from `hid_bpf.c`: changed hidraw bytes, expected callback counters, successful helper return values, blocked requests returning the chosen errno values, descriptor size growth, workqueue-injected reports, and no unbounded recursion.
