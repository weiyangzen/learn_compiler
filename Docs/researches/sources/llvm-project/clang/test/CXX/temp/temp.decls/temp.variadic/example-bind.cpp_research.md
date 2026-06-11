# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-bind.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-bind.cpp`
Purpose: syntax-only C++11 example implementation of `bind` from N2080, used to stress variadic tuple plumbing plus binder dispatch. Key symbols are the homegrown traits (`add_reference`, `add_const_reference`, `enable_if`, `is_placeholder`, `is_bind_expression`), recursive `tuple`, index generation via `int_tuple` / `make_indexes`, and binder pipeline `bound_functor` -> `apply_functor` -> `mu`; it integrates as a positive Sema test, but study note: `mu(reference_wrapper<T>&, ...)` calls `bound_arg.get()` even though `reference_wrapper` only exposes conversion-to-`T&`, so that path is latent / uninstantiated in this file.
