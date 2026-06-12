# Research: sources/linux/tools/testing/crypto/chacha20-s390/run-tests.sh

## Purpose

`run-tests.sh` loads the s390 ChaCha20 test module repeatedly with different plaintext sizes and prints recent kernel logs. It exercises generic and s390-native ChaCha20 implementations around block boundaries and larger buffers.

## Important APIs/Data Structures

The script removes currently loaded `chacha*` modules, then loads `chacha_generic` and `chacha_s390`. It runs `insmod test_cipher.ko size=<N>` for boundary-adjacent small blocks, 4 KiB, and multi-megabyte buffers. It ends with `dmesg | tail -170` to show test output.

## Control Flow

The script clears existing ChaCha modules, inserts required providers, repeatedly inserts the test module with different `size` parameters, and prints dmesg. Comments note that `insmod` errors are expected because the module returns a failure code after running tests.

## Dependencies

It depends on root privileges, module loading support, `lsmod`, `rmmod`, `modprobe`, `insmod`, and `dmesg`. It also depends on a built `test_cipher.ko` in the current directory and an s390 environment with `chacha_s390` available.

## Integration Points

It is paired with the local Makefile and `test-cipher.c`. The script drives the module parameters that control plaintext size and relies on kernel logs for pass/fail details.

## Risks

The blanket `lsmod | grep chacha | xargs rmmod` can remove modules used by other workloads. Lack of `set -e` means failures may cascade. Dmesg tail length can omit earlier failures on noisy systems. It is architecture/provider-specific.

## Test/Build Signals

Successful runs show module log lines for each size in dmesg. Missing providers or module build artifacts appear as modprobe/insmod errors. The expected insmod error should be interpreted with the module's dmesg output, not alone.
