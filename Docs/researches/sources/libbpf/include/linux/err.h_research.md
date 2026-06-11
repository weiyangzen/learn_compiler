# Research: sources/libbpf/include/linux/err.h

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/include/linux/err.h`
- Purpose: kernel-style error-pointer helpers for userspace libbpf code.
- Key details: defines `MAX_ERRNO`, `IS_ERR_VALUE`, and inline helpers `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, `PTR_ERR_OR_ZERO`.
- Dependencies/integration: depends on `<linux/types.h>` and `<asm/errno.h>`; mirrors kernel conventions used widely in BPF/libbpf codepaths.
- Risks/study notes: pointer-error encoding assumes Linux-style negative errno values in low canonical address space; misuse is easy if mixed with ordinary pointer ownership APIs.
