# Research: sources/llvm-project/clang/www/compatibility.html

Source group: `group-006139-018917f97334`
Grouped report: `Docs/researches/groups/group-006139-018917f97334_research.md`

## `sources/llvm-project/clang/www/compatibility.html`

Purpose: user-facing migration/portability guide explaining why Clang rejects code other compilers may accept, with examples spanning C, Objective-C, C++, C++11, and Objective-C++.

Important symbols/configuration:
- Uses HTML 4.01 Strict doctype, shared `menu.css` / `content.css`, and SSI include `menu.html.incl`.
- Organized by anchor ids for specific diagnostics and portability topics: `#inline`, `#vector_builtins`, `#lvalue-cast`, `#inline-asm`, `#dep_lookup`, `#dep_lookup_bases`, `#bad_templates`, `#deleted-special-func`, `#implicit-downcasts`, etc.
- Embeds compiler diagnostic snippets using `span.error`, `span.note`, and `span.caret`, which are styled by `content.css`.
- Links to `builtins.py` for x86 builtin migration and to `../docs/LanguageExtensions.html#vectors`.

Dependencies and integration role:
- Serves as explanatory documentation for common Clang diagnostics and GCC-compatibility differences.
- Depends on `content.css` classes for rendered diagnostics and headings.
- Connects website docs to adjacent tooling/documentation: vector intrinsics headers, migration script, and language extension docs.

Risks:
- Introductory claim “up to C11 and C++11” is visibly dated relative to newer Clang standards support elsewhere.
- Diagnostic text is hardcoded; exact wording can drift as compiler diagnostics evolve.
- Guidance is intentionally example-based, so it may omit edge cases or later language-rule refinements.
- Some recommendations are target- or dialect-sensitive, such as GNU89 inline semantics and integrated-assembler behavior.

Study notes:
- The C section captures concrete front-end semantic differences: C99 inline linkage, rejection of lvalue casts, `__block` scope/protected-scope rules, and stricter inline-asm parsing.
- The C++ sections are especially useful for template lookup behavior: two-phase lookup, ADL, dependent base qualification, incomplete types at template definition, and invalid-unused templates.
- Objective-C / Objective-C++ notes focus on ABI and type-system strictness, including non-fragile ABI `sizeof` rejection and prohibition of implicit downcasts.
- This file is a compatibility handbook, not a spec: it explains intended Clang behavior and migration paths for non-portable code.
