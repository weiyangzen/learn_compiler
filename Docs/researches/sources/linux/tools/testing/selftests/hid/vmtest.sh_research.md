# Research: sources/linux/tools/testing/selftests/hid/vmtest.sh

## Purpose

`vmtest.sh` is a HID selftest VM runner. It boots a virtme-ng guest, optionally builds the kernel and HID selftests first, runs selected HID tests inside the VM, and reports kselftest-compatible KTAP-style pass/skip/fail summaries while checking for kernel oopses and error-level dmesg regressions.

## Important APIs and Data Structures

- Constants such as `SCRIPT_DIR`, `KERNEL_CHECKOUT`, `HID_BPF_TEST`, `HIDRAW_TEST`, `HID_BPF_PROGS`, `SSH_GUEST_PORT`, `QEMU_PIDFILE`, and `LOG` define paths, VM connection details, and temporary state.
- `TEST_NAMES` and `TEST_DESCS` define the selectable VM tests: `vm_hid_bpf`, `vm_hidraw`, and `vm_pytest`.
- `usage()`, `die()`, `check_args()`, `check_deps()`, and `check_vng()` handle user interface and preflight checks.
- `handle_build()` drives `vng --kconfig`, `vng --build`, HID-BPF object build, and HID selftest build.
- `vm_start()`, `vm_wait_for_ssh()`, `vm_mount_bpffs()`, and `vm_ssh()` encapsulate guest boot and command execution.
- `test_vm_hid_bpf()`, `test_vm_hidraw()`, and `test_vm_pytest()` are the per-test entry points invoked by `run_test()`.

## Control Flow

The script parses options for build mode, remote build host/container, QEMU binary, interactive shell mode, and verbosity. With no test names it selects all tests; otherwise it validates requested names before preflight checks. It optionally builds the kernel and HID artifacts, boots a virtme-ng VM, waits for SSH, mounts bpffs, then either opens an interactive guest shell or runs each selected test.

For each test, `run_test()` records pre-test dmesg oops and error counts, invokes the matching `test_*` function, then checks whether oops or error counts increased. The main loop converts return codes into KTAP `ok`, `ok ... # SKIP`, or `not ok` lines and exits with kselftest pass only when all tests passed or skipped.

## Dependencies

The script sources `../kselftest/ktap_helpers.sh` for kselftest status codes. It depends on `vng`, `busybox`, QEMU, `pkill`, `ssh`, `pytest`, built `hid_bpf` and `hidraw` binaries, and optionally `make`, kernel source checkout layout, and HID-BPF program sources. The guest must support SSH through virtme-ng's generated config and bpffs mounting.

## Integration Points

This file ties the HID selftest binaries, HID Python pytest suite, HID-BPF objects, kernel build tree, and virtme-ng VM into one execution path. It can run from inside a kernel checkout to boot the local source tree, pass pytest arguments after `--`, and expose an interactive shell in the same VM environment for debugging.

## Risks

Dependency and version assumptions are strict: unsupported `vng` versions only warn, but missing binaries skip all tests. The boot wait loop relies on the QEMU pidfile being created. `run_test()` treats any increase in dmesg error-level messages as failure, which is useful for kernel regressions but can be sensitive to unrelated guest noise. Shell argument handling uses `eval test_"${name}" "$@"`, so valid test-name filtering is important.

## Test/Build Signals

Preflight skip messages identify missing VM/test dependencies. Successful runs print a KTAP plan, per-test `ok` lines, a summary such as `SUMMARY: PASS=... SKIP=... FAIL=...`, and a log path. Build failures in `handle_build()` produce kselftest failures with explicit messages for kernel config/build, HID-BPF objects, or HID selftests.
