# Research: sources/linux/tools/testing/selftests/hid/hid_bpf.c

## Purpose

`hid_bpf.c` is the userspace kselftest driver for HID-BPF integration. It creates a synthetic UHID device, loads the generated `hid.skel.h` BPF skeleton, attaches selected HID `struct_ops` programs to that device, and validates that BPF programs can observe, modify, inject, filter, and forward HID input, output, raw request, and report-descriptor flows.

## Important APIs/Data Structures

- `FIXTURE(hid_bpf)` holds the synthetic `struct uhid_device`, an open hidraw fd, the BPF skeleton handle, and up to three attached `bpf_link` objects.
- `struct hid_hw_request_syscall_args` mirrors the syscall-test context consumed by BPF programs in `progs/hid.c`.
- `struct test_program` names a BPF program to autoload and later maps it to its matching `struct_ops` map by stripping the leading `hid_` prefix.
- `load_programs()` opens the skeleton, enables selected programs, writes `hid_id` into each `hid_bpf_ops` initial value, disables map autoattach, loads the object, attaches struct ops, attaches tracing/syscall programs, and opens hidraw.
- Test cases use libbpf APIs such as `bpf_object__find_program_by_name()`, `bpf_program__set_autoload()`, `bpf_map__attach_struct_ops()`, `bpf_prog_test_run_opts()`, and `bpf_obj_pin()`.

## Control Flow

Fixture setup calls `setup_uhid()` with the shared vendor descriptor from `hid_common.h`. Tests then call `LOAD_PROGRAMS()` for struct-ops cases or `LOAD_BPF` for direct syscall helper cases. After attachment, tests drive traffic by sending UHID input reports, reading or writing hidraw, issuing hidraw ioctls, or invoking BPF syscall programs with `bpf_prog_test_run_opts()`. Teardown destroys UHID, closes hidraw, detaches skeleton programs, destroys struct-ops links, and joins the UHID event thread.

The test cases cover basic device creation, simple input mutation, subprogram calls, duplicate attach rejection, detach/re-attach behavior, report ID and report descriptor mutation, helper-driven input/output/raw requests, filtering with negative errno-style returns, recursion prevention for helper calls, workqueue-delayed input injection, synchronous event multiplication, and `BPF_F_BEFORE` ordering.

## Dependencies

The file depends on `hid_common.h` for UHID setup, descriptor data, hidraw discovery, and synchronization helpers. It depends on `hid.skel.h`, generated from `progs/hid.c`, plus libbpf, kernel HID-BPF kfunc support, `/dev/uhid`, `/dev/hidraw*`, sysfs HID device discovery, and a writable bpffs path for the pin/unpin smoke check.

## Integration Points

This is a kselftest binary entry point: `main()` configures libbpf strict mode and print handling, then calls `test_harness_run()`. It integrates BPF-side code from `progs/hid.c` with the real kernel HID stack by targeting the runtime `hid_id` of a synthetic UHID device. The hidraw and UHID observations are the external behavioral checks that prove the BPF-side callbacks affected kernel HID processing.

## Risks

The tests are timing-sensitive around UHID startup, hidraw creation, workqueue completion, and sysfs discovery. They require root-equivalent permissions and kernel support for HID-BPF, struct ops, BPF workqueues, BPF syscall test runs, and fentry in the BPF object. Several assertions expect exact errno values from callback return codes, so kernel ABI changes can break tests even if behavior remains equivalent.

## Test/Build Signals

Build success requires the BPF skeleton for `progs/hid.c` and libbpf headers/libraries. Runtime success is signaled by all `TEST_F(hid_bpf, ...)` cases passing under `test_harness_run()`, including exact hidraw byte reads, ioctl/write return values, skeleton data counters, and no fixture teardown failures.
