# Research: sources/linux/arch/s390/kvm/vsie.c

## Purpose
This file implements nested virtualization support for s390 KVM via vSIE. It shadows a guest-provided SIE control block, validates and filters guest-3 execution state, manages shadow GMAPs and prefix mappings, forwards or pins satellite control blocks, runs nested SIE, and translates nested faults/intercepts back to guest 2.

## Important APIs/Data Structures
`struct vsie_page` is the core cached per-shadow-page object: it stores the shadow SCB, original pinned SCB pointer, cached guest addresses for forwarded blocks, a shadow gmap cache, an embedded shadow CRYCB, and a facility list buffer. Important entry points are `kvm_s390_handle_vsie()`, `kvm_s390_vsie_init()`, `kvm_s390_vsie_destroy()`, `kvm_s390_vsie_kick()`, and `kvm_s390_vsie_gmap_notifier()`. Major helpers include `shadow_scb()`, `shadow_crycb()`, `pin_blocks()`, `acquire_gmap_shadow()`, `map_prefix()`, `do_vsie_run()`, and `vsie_run()`.

## Control Flow
A nested SIE intercept enters `kvm_s390_handle_vsie()`, which validates support and privilege state, locates or allocates a cached `vsie_page`, pins the guest-2 SCB, shadows and validates state, pins/forwards auxiliary blocks, registers the shadow SCB on the host VCPU, and enters `vsie_run()`. `vsie_run()` acquires or refreshes a shadow GMAP, maps the prefix pages, updates intervention requests, then calls `do_vsie_run()` to execute nested SIE. After return it handles gmap faults, MVPG partial-execution, STFLE retry/setup, validity-intercept massaging, and loop/retry conditions before finally unshadowing and unpinning everything.

## Dependencies
This code depends on `kvm-s390.h`, guest access helpers, GMAP shadow infrastructure, SCLP/facility detection, SIE execution helpers, thread/guest-mode transfer helpers, and host page pinning/dirty tracking. It also relies on detailed knowledge of SIE block layout, CRYCB formats, prefix semantics, and nested-dat fault signaling.

## Integration Points
`priv.c` dispatches the SIE instruction here. The file interacts closely with GMAP child/shadow management, KVM VCPU kick/blocking logic, interrupt delivery, and CPU feature exposure from the common s390 KVM model. `kvm_s390_vsie_kick()` lets outside code force a nested SIE exit using the registered shadow block pointer.

## Risks
This is one of the highest-risk files in the set because it mixes nested architectural correctness, page pinning, cached object reuse, and concurrent invalidation. Prefix remapping and gmap shadow validity are especially subtle, and mis-filtering SIE block bits can expose unsupported facilities or generate wrong validity intercepts. Cleanup bugs could also leak pinned pages or stale shadow mappings.

## Test/Build Signals
Build coverage comes from s390 KVM with nested virtualization enabled. Runtime signals come from nested guest execution, facility filtering behavior, MVPG or STFLE nested paths, and stability under guest memory invalidation. Shadow-gmap reuse and create counters in KVM stats are also useful operational indicators.
