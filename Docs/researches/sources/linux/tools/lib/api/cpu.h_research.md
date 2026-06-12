# Research: sources/linux/tools/lib/api/cpu.h

## Purpose
This header declares the libapi CPU helper interface.

## Important APIs/Data Structures
- Include guard: `__API_CPU__`.
- Public API: `int cpu__get_max_freq(unsigned long long *freq);`.

## Control Flow
- No runtime control flow; it provides a declaration consumed by C translation units.

## Dependencies
- No included headers are required by this declaration.
- The implementation lives in `sources/linux/tools/lib/api/cpu.c`.

## Integration Points
- Installed by the libapi makefile as `include/api/cpu.h`.
- Included by tools that need to query CPU max frequency through libapi.

## Risks
- The header does not document units; callers need implementation/sysfs knowledge that `cpuinfo_max_freq` is in kHz.
- The pointer argument is not annotated for nullability, so callers must avoid passing `NULL`.

## Test/Build Signals
- Build failures catch signature mismatches between this declaration and `cpu.c`.
- API consumers can compile by including `api/cpu.h` and linking with `libapi.a`.
