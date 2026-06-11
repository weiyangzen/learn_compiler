# Research: sources/llvm-project/clang/test/SemaCXX/pass-object-size.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pass-object-size.cpp`
Comprehensive test for `pass_object_size` parameters: function addressability bans, overload resolution notes, template members, virtual overrides, odd address-of spellings, constexpr attribute arguments, lambda restrictions, and a prior ICE in direct `(&foo)(args)` form. Key namespaces are `simple`, `templates`, `virt`, `why`, `constexpr_support`, `lambdas`, and `ovlbug`. Integration is attribute semantics plus function-type formation and overload resolution; risk is high because it alters the callable type model.
