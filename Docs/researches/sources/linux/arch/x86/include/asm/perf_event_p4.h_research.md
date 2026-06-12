# Research: sources/linux/arch/x86/include/asm/perf_event_p4.h

## Purpose
Encodes the old NetBurst/P4 PMU programming model, including ESCR/CCCR bitfields, Hyper-Threading-aware configuration packing, event enumerations, and PEBS metric support.

## Important APIs/Data Structures
- `ARCH_P4_*`, `P4_ESCR_*`, and `P4_CCCR_*` macros define the raw register fields for NetBurst ESCR and CCCR programming.
- The `p4_config_pack_*()` and `p4_config_unpack_*()` helpers formalize the 64-bit packed config format that carries HT selection, ESCR fields, and CCCR fields together.
- `p4_ht_active()`, `p4_ht_thread()`, `p4_should_swap_ts()`, `p4_default_cccr_conf()`, and `p4_default_escr_conf()` encode the thread-aware defaults required by shared PMU resources on Hyper-Threaded NetBurst systems.
- Large enums (`P4_EVENTS`, `P4_EVENT_OPCODES`, `P4_ESCR_EMASKS`, `P4_PEBS_METRIC`) enumerate the event namespace and aliasing/PEBS metadata the PMU driver consumes.

## Control Flow
The inline flow is mostly about normalizing packed configs and adapting them to HT topology. Helper predicates derive whether an event is cascaded, whether thread selectors need swapping, and which overflow PMI target or privilege masks should be programmed for a given logical CPU.

## Dependencies
- Includes: `<linux/cpu.h>`, `<linux/bitops.h>`.
- Configuration gates visible in this header: `CONFIG_HT_SHIFT`, `CONFIG_HT`, `CONFIG_MASK`, `CONFIG_ALIASABLE`, `CONFIG_MASK_ESCR`, `CONFIG_MASK_CCCR`, `CONFIG_EVENT_ALIAS_MASK`, `CONFIG_EVENT_ALIAS_IMMUTABLE_BITS`, `CONFIG_SMP`, `CONFIG_ENABLE`, ....
- Named types declared locally include `enum P4_EVENTS`, `enum P4_EVENT_OPCODES`, `enum P4_ESCR_EMASKS`, `enum P4_PEBS_METRIC`.
- Callable surface visible from this header includes `p4_ht_config_thread`, `if`.

## Integration Points
- Consumed by the P4-specific PMU driver path that translates generic perf events into NetBurst register programming.
- Depends on CPU topology/per-CPU sibling information to implement the Hyper-Threading-aware defaults correctly.

## Risks
- NetBurst is old, but this header still encodes real hardware semantics; incorrect aliasing or thread-selection logic can program the wrong counters on shared-MSR systems.
- The packed-config format carries kernel-private bits as well as raw fields, so changes must preserve what is mutable versus immutable.

## Test/Build Signals
- Meaningful validation comes from P4/old Xeon PMU support builds and event-encoding tests that exercise aliasing, HT selection, and PEBS metric bits.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.
