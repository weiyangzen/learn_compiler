# Research: sources/linux/virt/kvm/binary_stats.c

## Purpose
Common KVM binary statistics descriptor and userspace copy support.

## Important APIs/data structures
Implements logic around KVM stat descriptors and user access to binary stats data.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
KVM ioctl/stat paths query descriptor metadata and copy selected statistics to userspace buffers with bounds checking.

## Dependencies
Uses `linux/kvm_host.h`, `linux/kvm.h`, errno handling, and usercopy helpers.

## Integration points
Backs KVM userspace ABI for binary statistics exposure.

## Risks
ABI layout and bounds validation are critical; bad descriptor sizes or copy offsets can break userspace tooling.

## Test/build signals
KVM selftests or userspace stat readers should be able to enumerate/read binary stats successfully.
