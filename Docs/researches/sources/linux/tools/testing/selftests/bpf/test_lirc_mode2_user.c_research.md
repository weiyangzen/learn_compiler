# Research: sources/linux/tools/testing/selftests/bpf/test_lirc_mode2_user.c

## Purpose
This user-space test loads a `BPF_PROG_TYPE_LIRC_MODE2` program, attaches it to an rc-loopback LIRC character device, writes raw IR samples, and verifies decoded input events.

## Important APIs/Data Structures
The program uses `bpf_prog_test_load()`, `bpf_prog_attach()`, `bpf_prog_detach2()`, `bpf_prog_query()`, `poll()`, `read()`, `write()`, and Linux input event types. It writes two integer IR samples and expects one `EV_MSC/MSC_SCAN` event with value `0xdead` and one `EV_REL/REL_Y` event with value `1`.

## Control Flow
`main()` requires two arguments: lirc device and input event device. It loads `test_lirc_mode2_kern.bpf.o`, opens both devices nonblocking, verifies detach-before-attach returns `-ENOENT`, queries for zero attached programs, attaches the BPF program, writes the first IR sample and polls until the scan event appears, writes the second sample and polls until the relative event appears, verifies one program is attached, then detaches successfully.

## Dependencies
It depends on libbpf, BPF syscall wrappers, `bpf_util.h`, `testing_helpers.h`, LIRC mode2 kernel support, rc-loopback, and valid device nodes supplied by the shell wrapper.

## Integration Points
The file is driven by `test_lirc_mode2.sh` and pairs with the BPF object `test_lirc_mode2_kern.bpf.o`. It validates the kernel LIRC BPF attach/query/detach API and decoded event propagation through input devices.

## Risks
The polling loops have no explicit retry limit, so a missing decoded event can hang until the external test harness times out. Device mismatch between lirc and input event arguments will cause false failures. Error handling returns early without closing all descriptors.

## Test/Build Signals
Build success requires libbpf and Linux input/BPF headers. Runtime success is zero exit after attach, event validation, query count check, and detach.
