# Reflection Skills Lab Proof

## Installed Skills Location

```text
~/.codex/skills/
## Skill 1: Post Task Retro

Trigger Prompt:

I finished my Reflection Skills Lab setup. Before I move on, capture what I learned from this task in a short retro.

Example Output:

## Outcome
- What I finished: I completed the Reflection Skills Lab setup and got the environment ready to move on.
- How I verified it: I confirmed the setup was finished and usable for the next step.

## What I Learned
- Worked: Taking the setup step by step made it easier to stay organized and avoid missing anything.
- Risk or mistake: Setup tasks can look done before every dependency or instruction has actually been checked.
- Reusable rule: Before moving on, do one final pass to confirm the setup is complete and the workspace is ready for the next task.

## Skill 2: Error Autopsy

Trigger Prompt:

The test failed after my last change. Here is the error:

ModuleNotFoundError: No module named 'requests'

Walk me through an error autopsy.

Example Output:

## Symptom
- What failed: The test run crashed with ModuleNotFoundError: No module named 'requests'.
- Observable signal: Python could not import the requests package at runtime.

## Hypotheses (ranked)
1. requests is used in your code or tests, but it is not installed in the environment running the tests.
2. The last change added or exposed an import requests path that only appears in hidden tests or a file not present in the repo snapshot.
3. requests is supposed to be a dependency, but it was never added to the project manifest or install step.

## Smallest check
- Do this next: Search the codebase and dependency files for requests and check whether it is declared anywhere.
- What result would confirm / kill #1: If requests is imported but not listed in dependencies, that confirms the environment is missing a required package.

## Root cause (one line)
The test environment does not have requests available, and the project likely does not declare it as an installed dependency.

## Fix or next action (one line)
Add requests to the project’s dependency list or remove the import and replace it with a library already guaranteed to be installed.

## Learning tag (optional)
Dependency hygiene: any runtime import needs to be either declared in project dependencies or avoided entirely.

## Skill 3: Weekly Skill Review

Example output:

Inputs used

- Debugging note: changed multiple files before checking the error source.
- Setup note: verified each step before moving forward.
- Reflection note: short retros helped memory and retention.

Themes

1. Debugging discipline
2. Step-by-step verification
3. Lightweight reflection

Next week's practice focus (one)

Focus: Verify the source of an issue before changing more than one thing.

Why this one:
It addresses the biggest debugging blocker and reinforces the verification habit.

How I'll practice

1. Write down the suspected error source before editing code.
2. Make one change at a time and verify the result.
3. Write a short retro after debugging sessions.

Parked for later

- Expanding the retro habit into a more detailed weekly journal.


Description change:

Changed the description so it activates for weekly reviews, synthesizing retros and error notes, identifying learning themes, and selecting one deliberate practice focus.


## Learning Insight

I learned that structured reflection skills help turn completed tasks, debugging problems, and weekly notes into reusable learning habits.