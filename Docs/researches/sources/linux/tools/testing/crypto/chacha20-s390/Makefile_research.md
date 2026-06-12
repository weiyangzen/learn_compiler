# Research: sources/linux/tools/testing/crypto/chacha20-s390/Makefile

## Purpose

This Makefile builds the s390 ChaCha20 kernel self-test module `test_cipher.ko` from `test-cipher.c` using the running kernel's external module build interface.

## Important APIs/Data Structures

`obj-m += test_cipher.o` declares a loadable module. `test_cipher-y := test-cipher.o` maps the module object to the source object. `all` invokes `make -C /lib/modules/$(uname -r)/build/ M=$(PWD) modules`. `clean` invokes the matching external-module clean target.

## Control Flow

The default build delegates entirely to the kernel build directory for the current running kernel. Clean delegates to the same build tree with `clean`.

## Dependencies

It depends on installed kernel headers/build tree for `uname -r`, GNU make, and a kernel configuration capable of building the crypto test module. The source is architecture-specific to s390 ChaCha20 testing.

## Integration Points

The resulting `test_cipher.ko` is loaded by `run-tests.sh`. It integrates with the in-kernel crypto API and compares generic and s390-native ChaCha20 implementations.

## Risks

Building against the running kernel may be wrong when testing a different kernel tree or cross-built kernel. Missing `/lib/modules/.../build` fails the build. The object name uses underscore while the source uses a hyphen, so the mapping line is required.

## Test/Build Signals

`make` should produce `test_cipher.ko`. `make clean` should remove external-module outputs. Runtime validation happens by loading the module with sizes from `run-tests.sh` and inspecting dmesg.
