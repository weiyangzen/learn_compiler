# Research: sources/linux/include/linux/memory.h

## Purpose
Declares generic memory block and memory group representations used by memory hotplug and sysfs topology. It exposes notifier registration, block device creation/removal, memory group management, and block ID helpers.

## Important APIs/Data Structures
- `struct memory_group` groups memory blocks by node and static/dynamic sizing, tracking present kernel and movable pages.
- `enum memory_block_state` names sysfs-visible and transitional online/offline states.
- `struct memory_block` stores section range, state, online type, node, zone, device, altmap, group linkage, and optional hwpoison count.
- `struct memory_notify` describes hotplug event PFN ranges.
- Callback priority macros order hotplug notifiers.
- APIs cover notifier registration, memory block device creation/removal/walking, group register/unregister/find/walk, block size advice, and block ID conversions.
- `text_mutex` is declared for sleepable kernel text modification synchronization.

## Control Flow
Memory hotplug code creates memory block devices for physical ranges, updates state during online/offline transitions, notifies registered subsystems in priority order, and maintains group accounting. Without `CONFIG_MEMORY_HOTPLUG`, many functions become no-op or `-ENODEV` stubs.

## Dependencies
Includes node, compiler, mutex, and memory hotplug definitions. Relies on sections, PFNs, zones, devices, altmaps, and notifier blocks.

## Integration Points
Integrates memory sysfs, hotplug state transitions, CXL/HMAT/memtier/cpuset/KSM/slab notifiers, NUMA node assignment, and architecture block-size policy.

## Risks
Memory block state is userspace-visible and serialized by device locks; wrong transitions can break hotplug tooling. Group accounting must stay consistent with online/offline pages. Notifier priority affects subsystem ordering. Disabled-config stubs can hide logic that only runs on hotplug builds.

## Test/Build Signals
Build signals include memory hotplug, NUMA, memory failure, and CXL/HMAT combinations. Runtime validation should cover sysfs block creation/removal, online/offline state transitions, notifier order, group accounting, block ID conversions, and advised max block size.
