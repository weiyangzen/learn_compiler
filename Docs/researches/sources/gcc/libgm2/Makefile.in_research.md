# Research: sources/gcc/libgm2/Makefile.in

## Purpose
Stores the generated Automake output for the top-level `libgm2` build, expanding `Makefile.am` plus Automake infrastructure into concrete recursive targets, dependency tracking, install, clean, and multilib rules.

## Important APIs/data structures
- Generated variable sets include Automake internals (`am__*`), configured tool substitutions (`CC`, `AR`, `RANLIB`, etc.), and the user-authored values mirrored from `Makefile.am` such as `SUBDIRS`, `AM_MAKEFLAGS`, `FLAGS_TO_PASS`, and `AUTOMAKE_OPTIONS`.
- Recursive targets include `all-recursive`, `check-recursive`, install/uninstall, clean variants, and multilib rules like `all-multi`, `install-multi`, `clean-multi`.
- Dependency metadata references `ACLOCAL_M4`, `am__aclocal_m4_deps`, `DIST_COMMON`, and generated config files.

## Control flow
- Being a generated makefile, control flow is declarative make logic: recurse into subdirectories, honor verbosity/dependency-tracking settings, regenerate files when autotools inputs change, and delegate multilib operations to `MULTIDO`/`MULTICLEAN`.
- Automake helper blocks detect GNU make features, manage dependency inclusion, and route recursive targets through `$(MAKE) $(AM_MAKEFLAGS)`.

## Dependencies
- Generated from `Makefile.am`, `configure`, `aclocal.m4`, `acinclude.m4`, and referenced GCC config macros.
- Depends on configured substitution values from `configure`.
- Pulls in multilib support via the included `../multilib.am` expansion.

## Integration points
- This is the actual file consumed by `make` after configuration.
- Acts as the bridge between autotools generation and concrete GCC/libgm2 builds.
- Uses `aclocal.m4`/`configure` dependency lists to know when regeneration is required.

## Risks
- Manual edits are brittle because regeneration will overwrite them.
- Because it is generated, the real source of truth is upstream in `Makefile.am` and the m4 macros; debugging here can help symptoms but should normally lead back to those inputs.
- Recursive make and multilib logic can mask where a failing sub-build originated.

## Test/build signals
- The primary signal is successful configured builds across recursive and multilib targets.
- Regeneration diffs after editing `Makefile.am` or macro files should be inspected to ensure intended propagation.
- Dependency lists embedded near the top show which autotools inputs are expected to trigger rebuilds.
