# Research: sources/llvm-project/clang/test/CXX/drs/cwg17xx.cpp

Source group: `group-005093-e257626da25f`
Grouped report: `Docs/researches/groups/group-005093-e257626da25f_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg17xx.cpp`
Purpose: `-verify` suite for selected CWG 1710-1794 issues, covering dependent `template` disambiguators, friend access through constructor templates, layout compatibility, lambda-to-function-pointer `noexcept`, pseudo-destructor parsing, list-init conversions, user-defined literal suffix rules, lambda member friendship/specialization, and template alias plumbing. Important symbols include `cwg1715::B/E`, `__is_layout_compatible` checks in `cwg1719`, the lambda conversion `static_assert` in `cwg1722`, pseudo-destructor expressions in `cwg1753`, and lambda friend/specialization cases in `cwg1780`. Dependencies are mostly verify diagnostics plus Clang builtins; integration role is front-end conformance for name lookup, overload resolution, traits, and lambda restrictions. Risks/study notes: several namespaces are explicitly marked `no`, `dup`, or `FIXME`, so some expectations intentionally encode current nonconforming behavior rather than final-standard intent.
