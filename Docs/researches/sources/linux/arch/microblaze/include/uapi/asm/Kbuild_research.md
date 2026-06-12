# Research: sources/linux/arch/microblaze/include/uapi/asm/Kbuild

## Purpose
This Kbuild file declares which subdirectories or generated headers are part of the `sources/linux/arch/microblaze/include/uapi/asm` build. It shapes compilation and header generation for the architecture rather than runtime behavior.

## Important APIs/Data Structures
Build-facing directives: generated-y += unistd_32.h, generic-y += ucontext.h. These lines are the effective API because they decide which objects, generated files, or subdirectories become visible to Kbuild.

## Control Flow
Kbuild evaluates the assignments in declaration order: generated-y += unistd_32.h, generic-y += ucontext.h. Runtime behavior is indirect and depends on the objects selected here being compiled into later link steps.

## Dependencies
Dependencies are primarily Kbuild-level: the objects or generated files named here must exist and satisfy the selected configuration symbols.

## Integration Points
Integration occurs by object selection: every listed object or subdirectory becomes part of the architecture image only if this file’s assignments remain aligned with configuration state.

## Risks
Build-rule drift is the main risk: adding or renaming objects elsewhere without updating this file can silently exclude required code or generated headers from the final image. Because the header is ABI-facing, even small layout or constant changes can break ptrace, loaders, libc assumptions, or existing userspace binaries.

## Test/Build Signals
Build inclusion is explicit through generated-y += unistd_32.h, generic-y += ucontext.h. There are no self-tests here; validation is whether Kbuild produces the expected objects and whether the resulting architecture image links and boots.
