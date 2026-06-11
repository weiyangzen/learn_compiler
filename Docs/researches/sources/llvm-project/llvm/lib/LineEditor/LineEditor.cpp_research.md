# Research: sources/llvm-project/llvm/lib/LineEditor/LineEditor.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/LineEditor/LineEditor.cpp`
Purpose: implements LLVM’s line editor abstraction, including completion support, persistent history, and a fallback mode when libedit is unavailable.

Important symbols/configuration:
- `LineEditor::getDefaultHistoryPath` chooses `~/.<prog>-history`.
- `ListCompleterConcept::complete` computes common-prefix insertion or completion listing.
- Under `HAVE_LIBEDIT`, `InternalData` holds `History`, `EditLine`, prompt state, and deferred completion output.
- `ElCompletionFn` is the key libedit tab-completion hook; it either inserts text or stages/display completion lists using a two-step cursor trick.
- Without libedit, `readLine()` is a manual prompt + `fgets` loop; history operations become no-ops.

Dependencies:
- Uses LLVM support/path utilities and, conditionally, libedit `histedit.h`.

Integration role:
- Provides REPL-style input services to LLVM tools while allowing the same API to function on systems without libedit.

Risks:
- Completion display logic depends on hardcoded control characters and comments explicitly note it breaks if users rebind keys in libedit.
- Fallback mode loses history and advanced editing entirely.
- Destructor always writes a trailing newline to output, which is observable UI behavior.

Study notes:
- The libedit backend is more stateful than the public API suggests.
- Completion semantics are based on `TypedText` versus `DisplayText`; insertion may differ from the shown menu.
