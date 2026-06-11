# Research: sources/llvm-project/clang/lib/AST/TemplateName.cpp

Source group: `group-004839-5db051f49b78`
Grouped report: `Docs/researches/groups/group-004839-5db051f49b78_research.md`

## `sources/llvm-project/clang/lib/AST/TemplateName.cpp`
- Purpose: implements `TemplateName` and its storage forms, including qualified, dependent, substituted, assumed, overloaded, and deduced template names with default arguments.
- Important symbols: `DeducedTemplateStorage` plus its `Profile`; `SubstTemplateTemplateParmStorage` / `SubstTemplateTemplateParmPackStorage` getters and profiling; `IdentifierOrOverloadedOperator` compact tagged representation; `TemplateName` constructors, `getKind`, `getAsTemplateDecl`, `getTemplateDeclAndDefaultArgs`, `desugar`, kind-specific accessors, `getQualifierAndTemplateKeyword`, `getDependence`, and `print`; `DependentTemplateStorage::print/getDependence`; diagnostic `operator<<`.
- Dependencies/configuration: relies on template decl AST nodes, `NestedNameSpecifier`, `TemplateArgument`, `PrettyPrinter`, `OperatorKinds`, and `llvm::FoldingSetNodeID`.
- Integration role: this file defines how template names are normalized, desugared, profiled, printed, and classified for dependence. It is the glue between raw declarations and sugared template-name forms embedded in types and expressions.
- Risks: several paths assume invalid states cannot survive this far (`llvm_unreachable` for overloaded templates in dependence queries, invalid operators, etc.). Dependence computation has a defensive hack around partially initialized decl contexts during PCH reading. Printed output intentionally prefers underlying targets for some using-template cases, so textual form is policy-driven rather than a direct echo of syntax.
- Study notes: the key distinction is between wrapper sugar (`QualifiedTemplateName`, `UsingShadowDecl`, substitution, deduced defaults) and the eventual underlying `TemplateDecl`. `desugar()` and `getTemplateDeclAndDefaultArgs()` are the main normalization entry points.
