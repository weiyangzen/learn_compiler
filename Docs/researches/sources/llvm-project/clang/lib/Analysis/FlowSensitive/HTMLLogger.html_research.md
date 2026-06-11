# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.html

Source group: `group-004846-d120b45cec9a`
Grouped report: `Docs/researches/groups/group-004846-d120b45cec9a_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.html`
- Purpose: static HTML shell plus templates for the interactive analysis report.
- Important structure: `<template id="value-template">` for recursive value rendering; sections for `timeline`, `function`, `block`, and `element`; `<script>` bootstraps `HTMLLoggerData`, color generation, selection watching, and template copying.
- Dependencies: consumes JSON schema produced by `HTMLLogger.cpp`, styling from `HTMLLogger.css`, and the template/selection engine in `HTMLLogger.js`.
- Integration role: declarative view layer. Templates are re-inflated based on active selections, allowing the logger to ship one self-contained file instead of a web app plus backend.
- Risks/study notes: rendering assumes specific keys like `states`, `cfg`, `timeline`, `selection.*`, and recursive `v` objects. Any producer/consumer schema drift will break the UI silently.
