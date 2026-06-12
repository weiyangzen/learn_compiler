# Research: sources/linux/tools/testing/selftests/hid/hid_common.h

## Purpose

`hid_common.h` is the shared C harness for the HID C selftests in this directory. It abstracts creation and teardown of synthetic UHID devices, handles the UHID control-channel protocol, exposes a common HID report descriptor and feature report payload, locates the corresponding kernel HID and hidraw nodes, and provides helpers used by both `hidraw.c` and `hid_bpf.c`.

## Important APIs/Data Structures

- `struct uhid_device` records the unique synthetic device id, UHID fd, kernel HID id, bus/vendor/product ids, and the listener thread.
- `rdesc[]` is a vendor-defined report descriptor with input, output, feature, and multiple report IDs used as the common test device contract.
- `feature_data[]` is the canned payload returned for successful UHID `GET_REPORT` requests.
- `uhid_write()`, `uhid_create()`, `uhid_destroy()`, `uhid_event()`, `uhid_read_events_thread()`, and `uhid_start_listener()` implement the UHID protocol loop.
- `uhid_send_event()` injects input reports through `UHID_INPUT2`.
- `get_hid_id()`, `get_hidraw()`, `open_hidraw()`, and `setup_uhid()` connect synthetic device creation to the kernel-visible HID and hidraw interfaces.

## Control Flow

`setup_uhid()` seeds a random physical id, opens `/dev/uhid`, sends `UHID_CREATE`, discovers the kernel HID id under `/sys/devices/virtual/misc/uhid`, and starts a polling listener thread. The listener reads UHID events until `UHID_STOP`, answering `GET_REPORT` and `SET_REPORT` requests and capturing output reports into `output_report`. Test code can then inject input data with `uhid_send_event()` and observe kernel results through hidraw.

Device matching relies on bus/vendor/product name fragments and the random `PHYS=<dev_id>` line in each candidate sysfs `uevent`. Hidraw lookup walks the same sysfs subtree and opens the matching `/dev/hidrawN` node.

## Dependencies

The header depends on `kselftest_harness.h`, pthreads, poll, dirent/fnmatch sysfs scans, Linux UHID and hidraw UAPI headers, `/dev/uhid`, `/dev/hidraw*`, and `/sys/devices/virtual/misc/uhid`. It also assumes the test process has permission to create UHID devices and open hidraw nodes.

## Integration Points

`hidraw.c` uses this header as its entire device fixture backend. `hid_bpf.c` uses it to create the target HID device, discover the numeric `hid_id` written into BPF `struct hid_bpf_ops`, open hidraw, and synchronize output-report delivery. The exported globals `uhid_output_mtx`, `uhid_output_cond`, and `output_report` are intentionally shared test synchronization points.

## Risks

The helper stores thread arguments on the stack while starting the listener thread; correctness relies on the child copying those values before `uhid_start_listener()` returns after the `UHID_START` condition. Sysfs discovery is retry based and can fail on slow systems. The random `dev_id` range is small, so parallel tests could collide. Header-level static globals are convenient for single-test-binary use but would be fragile if combined into a larger shared translation unit.

## Test/Build Signals

Successful use is shown by fixture setup in `hidraw.c` and `hid_bpf.c`: `setup_uhid()` returns zero, `hid_id` is positive, hidraw opens successfully, UHID output conditions are signaled when expected, and teardown joins the listener without UHID protocol errors.
