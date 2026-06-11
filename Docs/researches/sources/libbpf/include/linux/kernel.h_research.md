# Research: sources/libbpf/include/linux/kernel.h

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/include/linux/kernel.h`
- Purpose: small userspace clone of common Linux kernel utility macros.
- Key details: defines `offsetof`, `container_of`, `max`, `min`, `roundup`, `ARRAY_SIZE`, `__KERNEL_DIV_ROUND_UP`, and endian conversion helpers `be32_to_cpu`/`cpu_to_be32`/`be64_to_cpu`/`cpu_to_be64`.
- Dependencies/integration: includes `linux/compiler.h`; `container_of` and typed min/max macros rely on GNU `typeof` and compile-time type checks.
- Risks/study notes: macros evaluate arguments once in most cases via temporaries, but callers still need care with side effects; byte-order handling hard-errors if compiler byte-order macros are unavailable.
