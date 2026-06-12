# Research: sources/linux/tools/perf/arch/s390/util/pmu.c

## Purpose
- Marks selected s390 PMUs as user-selectable during perf PMU initialization.

## Important APIs/Data Structures
- `perf_pmu__arch_init(struct perf_pmu *pmu)` is the s390 PMU initialization hook.
- `S390_PMUPAI_CRYPTO`, `S390_PMUPAI_EXT`, and `S390_PMUCPUM_CF` name PMUs made selectable.
- `pmu->selectable` is set for matching PMU names.

## Control Flow
- The hook compares the discovered PMU name against three known strings.
- Matching PMUs are marked selectable; all others are left unchanged.

## Dependencies
- Depends on generic perf PMU structures and string comparison.
- Relies on s390 PMU driver names remaining stable.

## Integration Points
- Called during perf PMU discovery for s390.
- Allows PAI and CPU-MF PMUs to be selected explicitly by users.

## Risks
- PMU name changes would silently stop setting `selectable`.
- The allowlist may need updates for new s390 PMUs.

## Test/Build Signals
- Build signal is successful s390 perf compilation.
- Runtime signal is the named PMUs appearing as selectable perf PMUs.
