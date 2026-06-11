# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/templates.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/templates.cpp`
- Template-heavy lambda regression file. It checks attributes, calls with dependent zero/null arguments, captures with user-defined types, return-type inference, use through higher-order templates, unevaluated `typeid`, nested captures with non-const copy ctors, and non-local lambda instantiation in variable initializers, defaults, and member initializers.
- Important symbols are `captures`, `infer_result`, `accept_lambda`, `p2::Boom`, `p5::double_capture`, and `NonLocalLambdaInstantiation::{X,defaults,X2}`. Integration is broad template instantiation behavior for lambda-generated entities.
