# Research: sources/llvm-project/flang/lib/Lower/PFTBuilder.cpp

## Purpose

`PFTBuilder.cpp` builds and dumps Flang's Pre-FIR Tree (PFT), the lowering-oriented structure that wraps parser constructs, program units, nested evaluations, lexical successors, branch targets, construct exits, entry points, and ordered variable lists.

It is the handoff layer between the parse/semantic frontend and FIR lowering. It also performs control-flow classification, structured-versus-unstructured lowering decisions, variable dependency ordering, host-module variable discovery, and debug-oriented USE-statement preservation.

## Important APIs and Data Structures

- `createPFT` walks a `parser::Program` with `PFTBuilder` and returns a `lower::pft::Program`.
- `PFTBuilder` maintains stacks for parent PFT nodes, evaluation lists, constructs/directives, DO constructs, contained units, labels, assigned labels, construct names, and current module/function state.
- `lower::pft::Evaluation` records parser node identity plus nested evaluations, parent construct, lexical/control successors, construct exit, labels, source positions, block markers, unstructured flags, and condition negation.
- `FunctionLikeUnit`, `ModuleLikeUnit`, `BlockDataUnit`, `Variable`, `Program`, and `PFTDumper` implement program-unit storage and diagnostics.
- `SymbolDependenceAnalysis` produces ordered variable lists, including equivalence aggregate stores, alias metadata, allocatable/pointer/target flags, and dependency depths.
- `visitAllSymbols`, `getScopeVariableList`, `getDependentVariableList`, and `getHostModuleVariableList` expose symbol discovery and ordered variable-list creation.
- Command-line flags `-no-structured-fir` and hidden `-lower-do-while-to-scf-while` affect lowering classification.

## Control Flow

The `PFTBuilder` visitor enters module-like units, function-like units, constructs, and directives in `Pre`, pushing nested evaluation lists and PFT parents. Statements that should become executable evaluations are added with source positions and labels. `IfStmt` action statements are converted into synthetic `IfConstruct` evaluations so later lowering sees a uniform construct shape. `Post` exits functions, modules, constructs, and directives, finalizing branch information and restoring stacks.

When exiting functions, the builder rewrites selected `IF (cond) GOTO/CYCLE` patterns into negated structured IF constructs, appends missing end-statement evaluations, analyzes branches, processes multiple entry points, and resets state for enclosing host units. Branch analysis marks control successors, new basic-block starts, construct exits, unstructured constructs, named construct lookup, IO branch specifiers, alternate returns, `STOP`/`RETURN`/`FAIL IMAGE`, assigned gotos, and DO/IF/SELECT control flow.

PFT dumping walks program units and nested evaluations, showing node names, print indices, new-block markers, unstructured markers, successors, source snippets, and contained units.

Variable-list construction starts from symbols in a scope, a single symbol, or referenced host-module variables. `SymbolDependenceAnalysis` first builds aggregate stores for non-common `EQUIVALENCE` sets, then recursively visits specification-expression dependencies, initialization expressions, character lengths, array/coarray bounds, namelist objects, procedure pointers, Cray pointees, and generic-hidden procedure pointers. It flattens variables by dependency depth so lowering can instantiate prerequisites first.

## Dependencies

The file depends on parser tree walking and parse-tree dumping, semantic contexts/scopes/symbols/tools, lowering options, PFT declarations, interval/equivalence support, support utilities, evaluate symbol collection, LLVM dense maps/sets, command-line flags, and debug streams.

It uses semantic information heavily: resolved symbols on parser names, scope lookup by source location, common-block detection, storage association/equivalence data, symbol attributes, shape/length/init expressions, procedure details, namelist details, host association, and intrinsic module flags.

## Integration Points

- FIR lowering consumes the PFT program returned by `createPFT`.
- OpenMP/OpenACC lowering relies on nested directive/construct evaluations, executable directive markers, construct exits, and `parentConstruct` links.
- Loop helpers in OpenMP utilities assume the nested `DoConstruct` shapes built here.
- Debug info generation can use preserved USE statement metadata when `LoweringOptions::getPreserveUseDebugInfo()` is enabled.
- Variable instantiation uses `getScopeVariableList`, `getDependentVariableList`, and `getHostModuleVariableList` to allocate symbols in a dependency-safe order.
- Diagnostic/debug workflows use `dumpPFT`, `Program::dump`, `Evaluation::dump`, and variable dump methods.

## Risks

The builder relies on many parser and semantic invariants: labels must resolve, entry symbols must have subprogram details, begin statements must have symbols/scopes, and construct nesting must match expected shapes. Several unexpected cases are assertions or fatal errors rather than graceful diagnostics.

Control-flow rewriting is heuristic. It only handles forward branch targets at compatible nesting levels and deliberately favors later overlapping candidates. Incorrect rewriting could affect lexical successors, branch targets, or construct boundaries. DO WHILE structured lowering is flag-dependent, and real-valued loop controls or unbounded loops force unstructured treatment.

Variable dependency ordering has fragile corners around host-associated equivalence sets, common blocks, compiler-created symbols, derived type components encountered in specification expressions, generic procedure pointer hiding, namelists, and Cray pointers. Missing a dependency can instantiate variables in an invalid order; over-collecting can create unnecessary aggregate stores.

## Test and Build Signals

PFT tests should cover main programs with and without program statements, modules, submodules, separate module subprograms, block data, internal procedures, compiler directives at top level and in contains regions, OpenACC routine directives, OpenMP/OpenACC executable constructs, and preserved USE debug-info variants.

Control-flow tests should cover labeled gotos, computed and assigned gotos, alternate returns, arithmetic IF, IO ERR/EOR/END labels, `STOP`, `RETURN`, `FAIL IMAGE`, named and unnamed `EXIT`/`CYCLE`, structured and unstructured DO/IF/SELECT constructs, DO WHILE with the hidden flag, synthetic action-statement IF conversion, IF-GOTO rewrites, multiple entry points, and branches into construct bodies.

Variable-list tests should cover explicit shape dependencies, character length dependencies, initialization expressions, namelists, procedure pointers, statement functions, function result extents/type parameters, Cray pointees, common-block exclusions, local and host/module equivalence sets, allocatable/pointer/target flags, global detection, and host-associated module variable discovery.
