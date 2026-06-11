# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden.cpp`
This is the main test for `-fvisibility-inlines-hidden` across ordinary inline members, templates, explicit instantiations, GNU inline, lambdas, extern templates, and default-visible classes/namespaces. `X0`, `X1`, `X2`, `test1`-`test6`, `PR11642`, `test3`/`test4`, and `PR34811` verify which bodies become `linkonce_odr hidden`, `available_externally`, or remain default-visible. Risk is subtle: explicit visibility attributes and explicit instantiations often override the global inline-hiding rule.
