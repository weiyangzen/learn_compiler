# Research: sources/linux/tools/lib/bpf/libbpf_internal.h

## Purpose
`libbpf_internal.h` centralizes private libbpf helpers, compatibility definitions, internal data structures, error wrappers, BTF/BTF.ext utilities, feature-cache declarations, FD helpers, ELF helpers, and SHA-256 declarations. It is the internal glue layer used by many libbpf implementation files.

## Important APIs/Data Structures
- Compatibility constants: `EM_BPF`, BPF relocation constants, `SHT_LLVM_ADDRSIG`, `ELF_C_READ_MMAP`, `ELF64_ST_VISIBILITY`, and `JUMPTABLES_SEC`.
- BTF construction macros: `BTF_INFO_ENC`, `BTF_TYPE_ENC`, `BTF_INT_ENC`, `BTF_MEMBER_ENC`, `BTF_PARAM_ENC`, `BTF_VAR_SECINFO_ENC`, and tag/float helpers.
- Logging wrappers: `libbpf_print`, `pr_warn`, `pr_info`, `pr_debug`, and `errstr`.
- Internal `struct bpf_link` stores detach/dealloc callbacks, pin path, FD, and disconnected state.
- Memory/string helpers: `libbpf_reallocarray`, `libbpf_strlcpy`, `libbpf_add_mem`, `libbpf_ensure_mem`, `libbpf_is_mem_zeroed`.
- Option validation helpers: `libbpf_validate_opts`, `OPTS_VALID`, `OPTS_HAS`, `OPTS_GET`, `OPTS_SET`, and `OPTS_ZEROED`.
- BTF map definition state: enum `map_def_parts`, `struct btf_map_def`, and `parse_btf_map_def`.
- Kernel feature cache: enum `kern_feature_id`, enum `kern_feature_result`, `struct kern_feature_cache`, `feat_supported`, `kernel_supports`, and `bpf_object_set_feat_cache`.
- BTF.ext structures: `struct btf_ext_info`, `struct btf_ext_header`, `struct btf_ext`, `struct btf_ext_info_sec`, minimum func/line info records, byte-swap helpers, and BTF field iterators.
- Error wrappers: `libbpf_err`, `libbpf_err_errno`, `libbpf_err_ptr`, and `libbpf_ptr`.
- FD/syscall helpers: `dup_good_fd`, `ensure_good_fd`, `sys_dup3`, `sys_memfd_create`, `reuse_fd`, and `probe_fd`.
- ELF and symbol helper declarations plus `libbpf_sha256`.

## Control Flow
The header has no standalone runtime flow, but it defines common patterns used throughout libbpf. Public-facing functions wrap return values with `libbpf_err` or `libbpf_err_ptr` to set `errno`. Option-consuming functions validate user option sizes and trailing zero bytes before reading fields. Internal BTF and BTF.ext flows use iterators to visit type IDs or string offsets, byte-swap records when object endianness differs, and pass validated metadata into loaders or the linker. FD helpers normalize descriptor ownership and avoid using descriptors 0 through 2 for long-lived libbpf handles.

## Dependencies
It includes standard/Unix headers, `<linux/err.h>`, `<libelf.h>`, `relo_core.h`, public `libbpf.h`, and `btf.h`. It depends on Linux syscalls such as `dup3` and `memfd_create`, libelf types, Linux BPF UAPI types, and internal BTF/CO-RE types.

## Integration Points
`libbpf_probes.c` uses kernel version, BTF encoding, raw BTF load, error wrappers, and array helpers. `libbpf_utils.c` implements `libbpf_errstr` and `libbpf_sha256` declared here. `linker.c` relies on BPF ELF constants, BTF field iterators, byte-swap helpers, map parsing declarations, FD syscalls, and error/log helpers. `netlink.c` and `nlattr.c` use option validation, logging, and libbpf-specific error codes.

## Risks
Because this header is widely included, changes can affect most libbpf implementation files. Option validation is ABI-critical: accepting non-zero trailing bytes would hide caller/library version mismatches, while rejecting valid shorter structs would break compatibility. Integer overflow and allocation helpers must remain conservative. FD ownership helpers can close descriptors on failure paths, so callers must match documented ownership. Endianness helpers are sensitive for BPF instruction relocation and BTF/BTF.ext serialization.

## Test/Build Signals
Build signals include compiling all libbpf implementation files with poisoned kernel integer typedefs and poisoned `reallocarray`, which catches forbidden internal usage. Unit or integration signals should cover option-size validation, error/errno propagation, FD duplication/reuse, BTF field iteration, endian byte-swapping, kernel feature cache lookup, and SHA-256 output. Linker and loader tests indirectly validate most helpers in this header.
