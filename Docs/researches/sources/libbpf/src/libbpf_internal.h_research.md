# Research: sources/libbpf/src/libbpf_internal.h

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf_internal.h`
- Purpose: internal-only utility header collecting portability hacks, symbol-versioning macros, logging/error helpers, option validation macros, BTF/ELF helpers, feature-probe definitions, fd utilities, and small inline algorithms used across libbpf internals.
- Important symbols/configuration: `#pragma GCC poison` blocks kernel-only typedefs and `reallocarray`; `DEFAULT_VERSION`/`COMPAT_VERSION` abstract shared-vs-static symbol export behavior; `struct bpf_link` defines common internal link state; `libbpf_reallocarray`, `libbpf_strlcpy`, `dup_good_fd`, `ensure_good_fd`, `reuse_fd` are foundational helpers; `OPTS_VALID`, `OPTS_HAS`, `OPTS_GET`, `OPTS_SET` implement public option-struct compatibility checks; `enum kern_feature_id` and `struct kern_feature_cache` define kernel capability caching.
- BTF/ELF role: defines `struct btf_ext`, field iterators, byte-swap helpers, `struct btf_map_def`, relocation/BTF load helpers, ELF symbol-resolution helpers, and CO-RE candidate APIs used by the linker and object loader.
- Dependencies/integration: pulls in `<libelf.h>`, `<linux/err.h>`, `<sys/syscall.h>`, `relo_core.h`, public `libbpf.h`, and `btf.h`. Many `.c` files in this subset depend on its macros for logging, error normalization, and option handling.
- Risks: this is dense infrastructure code with many ABI-adjacent assumptions: struct tail-zeroing, endian conversions, direct syscall use, and manual fd lifetime rules. `ensure_good_fd()` deliberately closes low fds after duping, so ownership assumptions matter. Feature caches and global helpers are easy places for subtle cross-platform behavior differences.
- Study notes: treat this as the internal contract layer. Understanding `libbpf_err*`, option validation macros, and BTF/ELF helper types makes the rest of the implementation much easier to read.
