# Research: sources/linux/include/linux/ptp_kvm.h

## Purpose
Declares architecture hooks for the virtual PTP clock used by KVM guests.

## Important APIs/Data Structures
APIs are `kvm_arch_ptp_init()`, `kvm_arch_ptp_exit()`, `kvm_arch_ptp_get_clock()`, and `kvm_arch_ptp_get_crosststamp()`. It references `struct timespec64` and `enum clocksource_ids`.

## Control Flow
The generic KVM PTP code initializes architecture support, reads guest-visible clock time, optionally obtains cross timestamps, and tears down support at exit.

## Dependencies
Includes clocksource ID and type headers.

## Integration Points
KVM guest timekeeping, virtual PHC devices, and architecture-specific paravirtual clock code use this interface.

## Risks
Cross timestamp values must be consistent with the reported clocksource. Architecture implementations must handle unsupported host/guest capabilities.

## Test/Build Signals
KVM PTP builds and guest time synchronization tests, including crosststamp support and init/exit paths, validate this header.
