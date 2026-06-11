# Research: sources/llvm-project/clang/lib/Parse/ParseTemplate.cpp

Source group: `group-004957-461cb91e3e89`
Grouped report: `Docs/researches/groups/group-004957-461cb91e3e89_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseTemplate.cpp`
- Purpose: implements core parsing for C++ templates: template declarations/specializations, template parameter lists, concept definitions, template arguments, template-id annotation, explicit instantiations, and late parsing of templated function bodies.
- Key symbols: `ParseTemplateDeclarationOrSpecialization` builds stacked template parameter lists across nested headers; `ParseDeclarationAfterTemplate` hands parsed template metadata into normal declaration parsing; `ParseConceptDefinition` handles `concept` declarations with requires-style constraint expressions.
- Template parameter parsing: `ParseTemplateParameters`, `ParseTemplateParameterList`, `ParseTemplateParameter`, `ParseTypeParameter`, `ParseTemplateTemplateParameter`, and `ParseNonTypeTemplateParameter` divide type / template-template / non-type parameter parsing and perform recovery for misplaced ellipses and missing delimiters.
- Constraint / modern C++ support: recognizes requires-clauses on template headers and template-template parameters, type constraints via `TryAnnotateTypeConstraint`, concept template parameters, placeholder-style concept usage, and C++26 checks for concept / variable template template parameters.
- Template-id machinery: `ParseTemplateIdAfterTemplateName`, `AnnotateTemplateIdToken`, and `AnnotateTemplateIdTokenAsType` parse `<...>` argument lists, split merged `>` tokens, and replace raw tokens with parser annotations consumed later by semantic analysis.
- Dependencies: depends on `Parser`, `Sema` actions, `DeclTemplate` / `ExprCXX` AST nodes, RAII parser scope helpers, `ParsedTemplate` support types, and declaration-specifier / scope machinery.
- Integration role: this file is the main parser-side coordinator between raw token streams and semantic template entities; it records enough structure for later lookup, instantiation, delayed body parsing, and error recovery.
- Late parsing path: `ParseLateTemplatedFuncDef` reenters saved declaration / template scopes, restores FP options, reinjects cached tokens, and parses deferred function bodies once sufficient context exists.
- Risks / edge cases: many branches rely on tentative parsing and token splitting around `>>`, `>=`, and adjacent tokens; invalid annotations can intentionally survive for later diagnostics; template depth management is delicate around default arguments and generic lambdas; some recoveries trade exactness for maintaining parse progress.
- Study notes: the most important control points are `ParseTemplateDeclarationOrSpecialization`, `ParseTemplateParameter`, `ParseTemplateArgument`, and `AnnotateTemplateIdToken`; read them together with `ParseGreaterThanInTemplateList` to understand how Clang keeps ambiguous template syntax parseable.
