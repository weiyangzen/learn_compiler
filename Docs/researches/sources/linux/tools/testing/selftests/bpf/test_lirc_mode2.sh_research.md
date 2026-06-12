# Research: sources/linux/tools/testing/selftests/bpf/test_lirc_mode2.sh

## Purpose
This shell test locates rc-loopback LIRC and input devices, verifies required tools and privileges, and runs the LIRC mode2 BPF user-space test.

## Important APIs/Data Structures
The script uses the kselftest skip code `4`, shell checks for root and command availability, and device discovery around rc-loopback. It invokes `test_lirc_mode2_user` with a `/dev/lircN` device and matching `/dev/input/eventM` device.

## Control Flow
The script exits skipped when prerequisites are missing. Otherwise it identifies the loopback IR receiver device, finds the corresponding lirc and input event device, and executes the compiled user program that loads and attaches the BPF decoder.

## Dependencies
It depends on Bash, root privileges, rc-core/rc-loopback kernel support, accessible `/dev/lirc*` and `/dev/input/event*` nodes, and the built `test_lirc_mode2_user` binary.

## Integration Points
It is the environment setup wrapper for `test_lirc_mode2_user.c`, connecting kselftest to real device nodes and rc-loopback kernel functionality.

## Risks
Device discovery is host-dependent. Missing kernel options, absent rc-loopback, no input permissions, or unavailable utilities should be treated as skip rather than test failure where possible.

## Test/Build Signals
Success is the user program returning zero. Skip status indicates unsupported hardware/kernel environment. Failures usually identify missing devices or BPF attach/IR decode errors.
