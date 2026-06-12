# Research: sources/linux/include/linux/agpgart.h

## Purpose
This header defines AGPGART frontend state and ioctl-facing kernel structures for AGP clients and controllers.

## Important APIs/Data Structures
Structures include `agp_info`, `agp_setup`, `agp_segment`, `agp_segment_priv`, `agp_region`, `agp_allocate`, `agp_bind`, `agp_unbind`, `agp_client`, `agp_controller`, `agp_file_private`, and `agp_front_data`. It also defines frontend access-flag bit positions.

## Control Flow
AGP frontend code tracks file-private permissions, controllers, clients, allocation keys, segments, and memory pool state while mediating requests to the backend API.

## Dependencies
It depends on mutexes, `linux/agp_backend.h`, and UAPI AGPGART definitions.

## Integration Points
The AGPGART character-device frontend uses these structures to translate userspace AGP operations into backend memory and aperture operations.

## Risks
Many structures carry linked-list pointers and allocation keys; stale entries or mismatched client/controller permissions can corrupt frontend state. Some fields mirror userspace ABI expectations.

## Test/Build Signals
Signals include AGPGART build coverage, ioctl compatibility, allocation/bind/unbind tests, and file permission transitions.
