# Research: sources/linux/tools/bpf/bpftool/gen.c

## Purpose
`gen.c` implements `bpftool gen`: generation of BPF skeleton headers, subskeleton headers, embedded-object C headers, and minimized CO-RE BTF files. It converts libbpf object/BTF metadata into C code and BTF artifacts consumed by user-space BPF applications.

## Important APIs/Data Structures
- Identifier helpers: `sanitize_identifier()`, `get_obj_name()`, `get_header_guard()`, `get_map_ident()`, and `get_datasec_ident()`.
- BTF/codegen helpers: `codegen()`, `codegen_datasec_def()`, `codegen_datasecs()`, `codegen_subskel_datasecs()`, `codegen_asserts()`, and `btf_dump__emit_type_decl()`.
- Skeleton builders: `codegen_maps_skeleton()`, `codegen_progs_skeleton()`, `codegen_attach_detach()`, `codegen_destroy()`, and `gen_trace()`.
- Struct-ops support: `gen_st_ops_shadow()`, `gen_st_ops_shadow_type()`, `walk_st_ops_shadow_vars()`, and `gen_st_ops_shadow_init()`.
- Command entry points: `do_skeleton()`, `do_subskeleton()`, `do_object()`, `do_min_core_btf()`, and `do_gen()`.
- Min-core-BTF state is held in `struct btfgen_info` and related sets/maps used by relocation-recording and type-marking helpers.

## Control Flow
`do_gen()` dispatches subcommands. `do_skeleton()` parses an object path and optional object name, mmaps the ELF object, opens it with libbpf, counts maps/programs, selects loader or normal skeleton generation, emits header preamble and C structs, generates map/program/link skeleton descriptors, emits open/load/attach/destroy helpers, and prints size/assertion checks. When `use_loader` or signing is active, `gen_trace()` asks libbpf to generate loader instructions, optionally signs them, and emits a header that loads through `bpf_load_and_run()`.

`do_subskeleton()` emits a smaller view intended to attach to a separately opened object, with pointers to maps, programs, and data sections. `do_object()` emits object bytes as C arrays. `do_min_core_btf()` records CO-RE relocations from one or more BPF objects, marks only the necessary source BTF graph, constructs a minimized BTF, and saves it through `btf_save_raw()`.

## Dependencies
This file depends heavily on libbpf object, program, map, BTF, BTF dump, CO-RE relocation, generated-loader, and skeleton APIs. It also depends on `main.h` globals such as `verifier_logs`, `use_loader`, `sign_progs`, `base_btf`, `private_key_path`, and `cert_path`; `json_writer.h` is included but generation primarily writes C text to stdout. System dependencies include `mmap()`, `stat()`, `open()`, page-size rounding, and optional crypto/signing support through `bpftool_prog_sign()`.

## Integration Points
`main.c` exposes `gen` and parses loader/signing/base-BTF options that affect generation. Generated skeletons target libbpf's public skeleton ABI (`struct bpf_object_skeleton`, `struct bpf_map_skeleton`, `struct bpf_prog_skeleton`) and internal skeleton helpers. BTF data-section generation aligns with map metadata from libbpf and BTF `DATASEC` records. Min-core-BTF integrates with CO-RE relocations in BPF object files and optional base BTF.

## Risks
Generated C must preserve ABI layout exactly; padding and alignment logic is conservative but sensitive to BTF offsets, map flags, and architecture assumptions. Identifier sanitization can create collisions if object, map, or variable names differ only by sanitized characters. Loader generation and signing have additional failure modes from verifier logs, missing keys/certs, and libbpf internal API changes. Minimized BTF correctness depends on marking all type dependencies reachable from CO-RE relocations.

## Test/Build Signals
Build signals include availability of libbpf internal headers and BTF/CO-RE APIs. Runtime signals include `bpftool gen skeleton obj.o`, `bpftool -L gen skeleton obj.o`, `bpftool gen subskeleton obj.o`, `bpftool gen object name obj.o`, and `bpftool gen min_core_btf vmlinux.btf out.btf obj.o`. Strong validation is compiling generated headers in C and C++ users, loading generated skeletons, checking struct_ops skeletons, and verifying CO-RE relocation success with minimized BTF.
