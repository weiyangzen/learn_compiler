# Research: sources/linux/scripts/Makefile.vmlinux

## Purpose
`Makefile.vmlinux` links and post-processes the final kernel image and built-in module metadata.

## Important APIs/data structures
It builds `vmlinux.unstripped`, `vmlinux`, `.builtin-dtbs-list`, optional `.builtin-dtbs.S/.o`, `.vmlinux.export.o`, `modules.builtin.modinfo`, `modules.builtin`, and optional `modules.builtin.ranges`. Commands include `wrap_dtbs`, `gen_dtbs_list`, `link_vmlinux`, `strip_relocs`, `modules_builtin_modinfo`, and `modules_builtin`.

## Control flow
The file wraps built-in DTBs when configured, optionally invokes an architecture pre-link object build, links `vmlinux.unstripped` through `scripts/link-vmlinux.sh`, runs optional BTF/sorttable dependencies, strips relocation/modinfo sections into final `vmlinux`, extracts built-in module info, derives built-in module names, and optionally generates address ranges.

## Dependencies
It depends on `vmlinux.o`, linker script `KBUILD_LDS`, `scripts/link-vmlinux.sh`, objcopy, optional arch postlink makefile, BTF tools, sorttable, DTB lists, and AWK scripts for ranges.

## Integration points
This is the final kernel image stage after `Makefile.vmlinux_o` and before packaging/install workflows.

## Risks
Section removal is architecture-sensitive, especially relocation handling. Built-in module metadata extraction trims padding for kmod compatibility, so binary formatting assumptions matter.

## Test/build signals
Full kernel builds should produce `vmlinux.unstripped`, final `vmlinux`, `modules.builtin`, and `modules.builtin.modinfo`; configured built-in DTBs and ranges should appear as extra outputs.
