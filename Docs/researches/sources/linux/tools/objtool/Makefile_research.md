# Research: sources/linux/tools/objtool/Makefile

## Purpose

This Makefile builds the host-side `objtool` binary and optional objtool features such as ORC, livepatch support, and disassembly.

## Important APIs and Data Structures

Key variables include `BUILD_ORC`, `ARCH_HAS_KLP`, `BUILD_KLP`, `BUILD_DISAS`, `OBJTOOL`, `OBJTOOL_IN`, `LIBSUBCMD`, `OBJTOOL_CFLAGS`, and `OBJTOOL_LDFLAGS`. Feature probes derive libxxhash, libelf, and libopcodes support.

## Control Flow

The file includes common tool make fragments, sets architecture features, probes optional libraries with host compiler snippets, exports feature flags, prepares libsubcmd output, invokes the tools build system to create `objtool-in.o`, runs `sync-check.sh`, then links the final `objtool` binary. Cleanup removes objtool outputs, generated feature files, fixdep artifacts, and libsubcmd output.

## Dependencies

It depends on host compiler tools, `tools/build`, `tools/lib/subcmd`, libelf, optional libxxhash, optional libopcodes/libbfd/libiberty/zlib combinations, pkg-config, and architecture include directories.

## Integration Points

The kernel build invokes this Makefile as a host tool build. Exported feature flags influence objtool source compilation, and libsubcmd is built as a bundled support library.

## Risks

Optional feature probes are environment-sensitive. `-Werror` can expose host compiler drift. Static libopcodes dependency combinations are heuristic. Clean targets use `OUTPUT`, so incorrect output paths can leave stale artifacts.

## Test and Build Signals

Good signals are successful libsubcmd build, `objtool-in.o` creation, final host link, correct feature defines in verbose builds, and `mrproper` removing the final binary.
