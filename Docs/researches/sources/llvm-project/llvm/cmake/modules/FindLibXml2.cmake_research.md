# Research: sources/llvm-project/llvm/cmake/modules/FindLibXml2.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/FindLibXml2.cmake`
- Purpose: locates libxml2 shared and optionally static libraries, then exposes imported targets with pkg-config-derived compile flags.
- Important symbols/configuration: `LIBXML2_INCLUDE_DIR`, `LIBXML2_LIBRARY`, `LIBXML2_STATIC_LIBRARY`, `LibXml2_FOUND`, `LIBXML2_INCLUDE_DIRS`, `LIBXML2_LIBRARIES`, `LIBXML2_DEFINITIONS`, imported targets `LibXml2::LibXml2` and `LibXml2::LibXml2Static`.
- Dependencies/integration: prefers pkg-config hints from `libxml-2.0`; static target also attaches transitive static deps from `PC_LIBXML_STATIC_LIBRARIES`.
- Risks/study notes: if `LIBXML2_LIBRARIES` is preset, it is copied into `LIBXML2_LIBRARY` cache first, which affects override semantics. Static-link dependency reconstruction excludes only `xml2` itself, so downstream link correctness depends on pkg-config completeness.
