# Research: sources/libabigail/libabigail.pc.in

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/libabigail.pc.in`
Purpose: `pkg-config` template for installed `libabigail` consumers.

Important symbols/configuration:
- Substituted paths: `prefix`, `exec_prefix`, `libdir`, `includedir`.
- Package metadata: `Name`, `Description`, `Version`.
- `Requires.private: libxml-2.0 >= @LIBXML2_VERSION@` records a private dependency on libxml2.
- `Libs: -L${libdir} -labigail` and `Cflags: -I${includedir}/libabigail` define the consumer compile/link contract.

Dependencies:
- Build-time substitution via configure tooling.
- Exposes libxml2 as a private dependency rather than public compile requirement.

Integration role:
- This is the install-time integration surface for downstream builds using `pkg-config`.
- The include path implies public headers install under `libabigail/`.

Risks:
- If downstream code directly uses transitive libxml2-exposed types from public headers, `Requires.private` may be insufficient for static or unusual builds.
- Any divergence between installed headers and `Cflags` include layout will break consumers immediately.

Study notes:
- Check whether public headers expose libxml2 types directly; if they do, the `private` dependency choice deserves scrutiny.
- The file confirms libabigail’s intended external consumption model more clearly than the C++ headers do.
