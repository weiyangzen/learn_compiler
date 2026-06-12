# Research: sources/llvm-project/bolt/lib/Passes/Inliner.cpp

## Purpose

`Inliner.cpp` implements BOLT's binary-function inliner. It inlines eligible direct calls and tail calls by copying callee basic blocks into caller functions, rewriting branch targets, preserving relevant metadata, and optionally adjusting profile counts. The implementation is deliberately conservative because binary-level inlining has limited support for exception handling, jump tables, CFI updates, stack-pointer manipulation, and target-specific control-flow hardening.

## Important APIs/Data Structures

The main APIs are `getInliningInfo`, `Inliner::findInliningCandidates`, `Inliner::inlineCall`, `Inliner::inlineCallsInFunction`, and `Inliner::runOnFunctions`. `InliningInfo` records whether a function can be inlined at any callsite, only at tail-call sites, or not at all, along with estimated regular and tail-call inlined sizes. `Inliner::SizeOfCallInst` and `SizeOfTailCallInst` cache target instruction sizes produced by `MCPlusBuilder`.

Command-line controls include `inline-ap`, `force-inline`, `skip-inline`, `inline-all`, `inline-ignore-leaf-cfi`, `inline-ignore-cfi`, `inline-limit`, `inline-max-iters`, `inline-small-functions`, `inline-small-functions-bytes`, and `no-inline`. Helper functions in `opts` decide whether inlining is enabled, whether a function must be considered or skipped, and synchronize implied options.

## Control Flow

`runOnFunctions` synchronizes options, exits if inlining is disabled, and runs iterative inlining up to `inline-max-iters` or `inline-limit`. Each iteration rebuilds `InliningCandidates`, sorts functions by execution count, and calls `inlineCallsInFunction`.

`getInliningInfo` rejects callees with SDT markers, EH ranges, multiple entries, jump tables, unsupported CFI settings, non-leaf behavior, or direct stack-pointer use unless the user forces consideration. It treats tail calls specially because tail-call inlining does not require the same stack assumptions. It also estimates size reductions when a single-block callee's final return can be removed.

`inlineCallsInFunction` processes caller blocks in hotness order. It only considers direct calls encoded with one expression operand and skips secondary entry points and recursive calls. It checks callee eligibility, callsite kind, size policy, AArch64 BTI constraints for indirect tail calls, and the global inlining limit. When a call is accepted, `inlineCall` performs the rewrite.

`inlineCall` splits the caller block before and after the call as needed, erases the call instruction, copies callee blocks into the caller, rewrites direct branch targets to the cloned blocks, strips annotations while preserving target-call annotations for x86/AArch64, converts callee tail calls to calls for non-tail callsites, propagates EH invoke metadata, removes returns for non-tail inlining, adds CFG edges, scales profile counts, restores the original first-block count, and recomputes landing pads.

## Dependencies

This file includes `Inliner.h`, `MCPlus.h`, and LLVM command-line support. It relies on `BinaryFunction`, `BinaryBasicBlock`, `BinaryContext`, `MCPlusBuilder`, `MCInst`, CFI/EH annotations, landing-pad recomputation, target hooks for stack pointer, calls, returns, tail calls, PAuth returns, BTI, and instruction-size computation.

## Integration Points

The pass operates as a `BinaryFunctionPass` over `BinaryContext` functions. It updates `Modified`, global inlining statistics, callee execution counts when `inline-ap` is enabled, caller inlining eligibility after tail-call-only code is inserted, and BOLT info output. It also exposes `getInliningInfo`, which is used by indirect call promotion when `icp-inline` restricts promotion to inlineable targets.

## Risks

The largest correctness risks are unwinding and exception metadata, stack-pointer semantics, branch target repair, AArch64 PAuth/BTI handling, and profile scaling. Forced inlining can bypass safety filters and may break unwinding or unsupported control flow. Multi-block callee insertion changes CFG topology and layout, so merge/split behavior must preserve successor counts and landing pads. The cached call-size estimates assume the target builder emits representative call encodings.

## Test/Build Signals

The primary runtime signal is `BOLT-INFO: inlined ... calls at ... call sites ... Change in binary size`. Debug logs include per-callsite inlining decisions. Tests should cover disabled options, force/skip lists, small-function thresholds, CFI rejection and override, tail-call-only callees, invoke metadata propagation, single-block return removal, AArch64 PAuth return splitting, BTI skip behavior, profile adjustment, iteration limits, and no recursive inlining.

