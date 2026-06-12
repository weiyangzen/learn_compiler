# Research: sources/linux/scripts/Makefile.randstruct

## Purpose
`Makefile.randstruct` configures randomized structure layout support for GCC-plugin builds.

## Important APIs/data structures
It defines randstruct plugin flags, seed file paths, and `DISABLE_RANDSTRUCT` opt-out flags, then adds plugin flags to `KBUILD_CFLAGS`.

## Control flow
When the randstruct GCC plugin is configured, the makefile adds the plugin shared object, points it at the generated randomization seed, exports disable flags, and contributes the plugin to the broader GCC plugin build path.

## Dependencies
It depends on the GCC randomize-layout plugin, generated randomization seed headers/files, and GCC plugin infrastructure.

## Integration points
Works with `Makefile.gcc-plugins` and global C compilation to randomize eligible struct layouts while allowing per-object opt-outs.

## Risks
Layout randomization changes ABI expectations inside the kernel and must not be applied to UAPI or externally constrained layouts. Seed consistency is important for reproducible module compatibility.

## Test/build signals
Randstruct builds should include the randomize layout plugin flag and seed path in C commands, and plugin build lists should include `randomize_layout_plugin.so`.
