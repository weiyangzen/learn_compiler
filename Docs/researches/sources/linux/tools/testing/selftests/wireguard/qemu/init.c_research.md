# Research: sources/linux/tools/testing/selftests/wireguard/qemu/init.c

## Purpose
This C program is the minimal init process for the WireGuard QEMU test guest. It prepares the guest environment, runs kernel-module selftests and WireGuard tests, checks for leaks, and powers off.

## Important APIs/Data Structures
Key helpers include `poweroff()`, `panic()`, `print_banner()`, `seed_rng()`, `set_time()`, `mount_filesystems()`, `enable_logging()`, `kmod_selftests()`, `launch_tests()`, `ensure_console()`, `clear_leaks()`, and `check_leaks()`. It uses mount, reboot, wait/exec, sysfs/procfs/debugfs, random seeding, and console device handling.

## Control Flow
`main()` ensures console availability, prints system information, mounts core pseudo-filesystems, seeds randomness, sets time, enables logging, clears leak state, runs module selftests and the test launcher, checks leak state, and then powers off. Failures call `panic()` and terminate the VM path.

## Dependencies
It depends on a Linux guest kernel with procfs, sysfs, debugfs support, WireGuard modules/tests installed in the initramfs, and QEMU poweroff semantics.

## Integration Points
The WireGuard QEMU Makefile builds and packages this program as guest init. It coordinates with in-guest test files and exposes success/failure through VM shutdown and logging.

## Risks
As PID 1, error handling is unforgiving: missing devices, mount failures, or absent test files can stop the guest. Leak checks depend on kernel debug facilities and may be unavailable in some configs.

## Test/Build Signals
Visible signals are colored banner/log messages, module selftest output, launched test process status, leak check output, and final poweroff versus panic behavior.
