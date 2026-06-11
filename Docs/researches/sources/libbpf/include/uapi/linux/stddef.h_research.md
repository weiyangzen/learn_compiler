# Research: sources/libbpf/include/uapi/linux/stddef.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/stddef.h`
Purpose: Linux UAPI compatibility helpers for inline annotation, mirrored struct groups, flexible arrays, and counted-by annotations across C/C++ and kernel/user builds.

Important symbols/configuration: `__always_inline`, `__struct_group_tag`, `__struct_group`, `__DECLARE_FLEX_ARRAY`, `__counted_by*` fallbacks, and `__kernel_nonstring`.

Dependencies/integration: standalone helper header. It is directly relevant to headers here that use `__struct_group`, notably `pkt_cls.h`.

Risks/study notes: these macros exist to preserve ABI-safe layout tricks across language modes; changing them can silently alter struct layout or compilation behavior. The C++ special case for flexible arrays is a notable portability accommodation.
