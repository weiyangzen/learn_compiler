# Research: sources/linux/lib/reed_solomon/Makefile

## Purpose
This Makefile connects the generic Reed-Solomon library and its test module to kernel configuration symbols. It is intentionally minimal.

## Important APIs/Data Structures
The build entries are `obj-$(CONFIG_REED_SOLOMON) += reed_solomon.o` and `obj-$(CONFIG_REED_SOLOMON_TEST) += test_rslib.o`. The encoder and decoder template files are included by `reed_solomon.c` rather than listed as separate objects.

## Control Flow
Kbuild includes `reed_solomon.o` when the library config is enabled and `test_rslib.o` when the test config is enabled. No custom rules or generated files are defined here.

## Dependencies
The file depends on Kbuild variable expansion and the corresponding Kconfig symbols. Functional compilation also depends on the source files included by `reed_solomon.c`.

## Integration Points
This is the build-level integration point for `reed_solomon.c` and `test_rslib.c`. Consumers of exported RS symbols depend on `CONFIG_REED_SOLOMON` selecting this object.

## Risks
Because `encode_rs.c` and `decode_rs.c` are include templates, they will not build independently; tooling that expects one object per source file must account for that. Enabling the test module without the library would be a Kconfig dependency issue rather than something handled in this Makefile.

## Test/Build Signals
Build success with `CONFIG_REED_SOLOMON` confirms the library object compiles. Enabling `CONFIG_REED_SOLOMON_TEST` should produce the self-unloading `test_rslib` module.

