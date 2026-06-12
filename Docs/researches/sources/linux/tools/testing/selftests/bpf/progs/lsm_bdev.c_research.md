# Research: sources/linux/tools/testing/selftests/bpf/progs/lsm_bdev.c
## Purpose
This file is a focused Linux BPF selftest source for block-device LSM storage and integrity hook behavior. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Local/declared structs: `verity_info`.
- BPF maps:
- `verity_devices (BPF_MAP_TYPE_HASH)`
- Globals/data symbols: `alloc_count`, `_license`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_copy_from_user`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_map_delete_elem`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `license`, `lsm.s/bdev_setintegrity`, `lsm/bdev_free_security`, `lsm.s/bdev_alloc_security`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `BPF_PROG [SEC("lsm.s/bdev_setintegrity")]`
- `BPF_PROG [SEC("lsm/bdev_free_security")]`
- `BPF_PROG [SEC("lsm.s/bdev_alloc_security")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 96 lines.
- SEC sections: `.maps`, `license`, `lsm.s/bdev_setintegrity`, `lsm/bdev_free_security`, `lsm.s/bdev_alloc_security`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
