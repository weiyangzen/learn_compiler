# Research: sources/linux/scripts/link-vmlinux.sh

## Purpose
`link-vmlinux.sh` orchestrates final kernel image linking, kallsyms generation, BTF integration, System.map creation, table sorting, and cleanup.

## Important APIs/Data Structures
Shell functions include `is_enabled()`, `info()`, `vmlinux_link()`, `kallsyms()`, `sysmap_and_kallsyms()`, `mksysmap()`, `sorttable()`, and `cleanup()`. It uses variables such as `LD`, `KBUILD_LDFLAGS`, `LDFLAGS_vmlinux`, `VMLINUX`, `kallsymso`, `btf_vmlinux_bin_o`, `arch_vmlinux_o`, `strip_debug`, and `generate_map`.

## Control Flow
After handling `clean` and verbosity, it builds `init/version-timestamp.o`, prepares optional arch prelink object, tracepoint warning update, dummy kallsyms, temporary links for KALLSYMS/BTF, optional extra kallsyms pass, final `vmlinux` link, BTF ID patching, `System.map` generation, optional table sorting, and kallsyms consistency comparison.

## Dependencies
It depends on Kbuild environment variables, `include/config/auto.conf`, linker/compiler/nm tools, `scripts/kallsyms`, `scripts/mksysmap`, `scripts/gen-btf.sh`, `scripts/file-size.sh`, `scripts/sorttable`, and optional `RESOLVE_BTFIDS`.

## Integration Points
This is the final link step for kernel builds. It integrates built archives, architecture objects, built-in DTBs, exported symbol object, version timestamp object, kallsyms object, BTF object, and map files.

## Risks
Kallsyms size convergence is delicate; inconsistent maps fail the build. Config-dependent object selection avoids expensive LTO relinks in some modes. Missing BTF tooling or table sorting failures abort with targeted diagnostics.

## Test/Build Signals
Build log lines `LD`, `KSYMS`, `AS`, `BTF`, `BTFIDS`, `NM`, and `SORTTAB` indicate progress. Final signals are `vmlinux`, `System.map`, `.vmlinux.d`, and no kallsyms consistency error.
