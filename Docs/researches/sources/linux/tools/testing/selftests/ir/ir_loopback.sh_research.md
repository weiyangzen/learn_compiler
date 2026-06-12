# Research: sources/linux/tools/testing/selftests/ir/ir_loopback.sh

## Purpose

`ir_loopback.sh` is the kselftest wrapper for the infrared loopback test. It enforces root/module prerequisites, loads `rc-loopback`, discovers the loopback rc device, and invokes the compiled `ir_loopback` helper.

## Important APIs and Data Structures

- `ksft_skip=4` encodes the kselftest skip exit code.
- Root detection uses `$UID`.
- Module probing uses `/sbin/modprobe -q -n rc-loopback` and `/sbin/modprobe rc-loopback`.
- `RCDEV` is derived from `/sys/class/rc/rc*/uevent` entries containing `DRV_NAME=rc-loopback`.

## Control Flow

The script skips when not root or when the loopback module is unavailable. It loads the module, finds the associated `rcN` name, then runs `./ir_loopback $RCDEV $RCDEV`, using the same loopback endpoint for sending and receiving.

## Dependencies

It depends on bash, root privileges, `/sbin/modprobe`, the `rc-loopback` kernel module, sysfs rc class entries, and the compiled `ir_loopback` binary in the current directory.

## Integration Points

The IR selftest Makefile registers this script as `TEST_PROGS` and builds `ir_loopback` as the helper it calls. The kselftest runner interprets exit code 4 as skip.

## Risks

The script assumes exactly usable `rc-loopback` sysfs entries and does not robustly handle multiple matches or an empty `RCDEV`. It exits with the helper status but does not unload the module or clean up state. Hard-coded `/sbin/modprobe` can be a portability issue.

## Test and Build Signals

Runtime signals are skip for non-root or missing module, successful module load and rc discovery, and the helper's pass/fail result after protocol loopback validation.
