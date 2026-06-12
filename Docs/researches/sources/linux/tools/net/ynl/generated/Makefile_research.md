# Research: sources/linux/tools/net/ynl/generated/Makefile

## Purpose
This Makefile generates, compiles, archives, cleans, regenerates, and installs YNL C bindings and RST documentation from netlink YAML specifications.

## Important APIs/Data Structures
Key variables include compiler flags, `TOOL` (`../pyynl/ynl_gen_c.py`), `TOOL_RST`, `SPECS_DIR`, `SPECS_PATHS`, unsupported generated families `GENS_UNSUP`, generated families `GENS`, source/header/object lists, and docs list `RSTS`. Per-family extra generator args include `YNL_GEN_ARG_ethtool`.

## Control Flow
`all` builds `protos.a`, generated headers, generated sources, optional kernel artifacts, uAPI artifacts, and RST docs. Pattern rules generate `%-user.h`, `%-user.c`, compile `%-user.o` with family-specific flags from `Makefile.deps`, and create `%.rst`. `clean` removes objects; `distclean` removes generated C, headers, archives, and docs; install targets copy headers, docs, and specs.

## Dependencies
It depends on GCC, kernel uAPI headers, YAML specs under `Documentation/netlink/specs`, `ynl_gen_c.py`, `ynl_gen_rst.py`, `ar`, and `install`. It includes `../Makefile.deps`.

## Integration Points
The top-level YNL Makefile depends on this directory to produce `generated/*-user.o` for `libynl.a`. Generated headers are installed under `include/ynl`, and generated docs/specs are installed under share/doc and share/ynl paths.

## Risks
`SPECS_PATHS` and `SPECS` are assigned twice, which is harmless but redundant. Variables `KHDRS`, `KSRCS`, and `UAPI` appear in `all` but are not defined in this file, so they rely on external or empty make expansion. Unsupported families are filtered out manually.

## Test/Build Signals
`make -C sources/linux/tools/net/ynl/generated` should generate C/RST files and `protos.a`. `make distclean` should remove generated artifacts. Compilation failures often indicate stale uAPI include settings in `Makefile.deps`.
