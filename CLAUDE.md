# CLAUDE.md - AI Assistant Guide for dbra

> Last Updated: 2025-11-19
> Repository: xiomaramg/dbra

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Development Workflow](#development-workflow)
- [Coding Conventions](#coding-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Git Workflow](#git-workflow)
- [AI Assistant Guidelines](#ai-assistant-guidelines)
- [Common Tasks](#common-tasks)

## Project Overview

**Status**: New Repository

This repository is currently in its initial stages. As the project develops, this section should be updated with:
- Project purpose and goals
- Target audience
- Key features
- Technology stack
- Dependencies and requirements

## Repository Structure

```
dbra/
├── .git/              # Git repository data
└── CLAUDE.md          # This file
```

### Expected Structure (To Be Created)

As the project develops, typical structures might include:

```
dbra/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── scripts/           # Utility scripts
├── config/            # Configuration files
├── .github/           # GitHub workflows and templates
├── README.md          # Project documentation
├── LICENSE            # License file
└── CLAUDE.md          # This file
```

## Development Workflow

### Initial Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dbra
   ```

2. **Install dependencies** (when applicable)
   - Check for `package.json`, `requirements.txt`, `go.mod`, or equivalent
   - Follow language-specific setup instructions

3. **Configure environment**
   - Check for `.env.example` or similar configuration templates
   - Set up local development environment

### Branch Strategy

- **Feature branches**: Create from main/master with descriptive names
  - Format: `feature/<description>` or `fix/<description>`
  - Claude branches: `claude/<session-id>-<description>`

- **Main branch**: Protected, requires review
- **Development branch**: Integration branch (if applicable)

### Making Changes

1. Create a new branch for your work
2. Make atomic, focused commits
3. Write clear commit messages (see Git Workflow section)
4. Test your changes thoroughly
5. Push to remote and create a pull request

## Coding Conventions

### General Principles

- **Readability**: Code should be self-documenting
- **Consistency**: Follow existing patterns in the codebase
- **Simplicity**: Prefer simple solutions over complex ones
- **DRY**: Don't Repeat Yourself - extract common patterns
- **YAGNI**: You Aren't Gonna Need It - avoid premature optimization

### Code Style

**To be defined based on project language:**

- Indentation (spaces vs tabs)
- Naming conventions (camelCase, snake_case, PascalCase)
- File organization
- Comment style
- Maximum line length
- Function/method size guidelines

### Documentation

- Document public APIs and complex logic
- Use inline comments sparingly for "why" not "what"
- Keep documentation up-to-date with code changes
- Include examples for non-obvious usage

### Error Handling

- Handle errors explicitly
- Provide meaningful error messages
- Log appropriately (distinguish between debug, info, warn, error)
- Don't suppress errors silently

### Security Best Practices

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate and sanitize all inputs
- Be aware of common vulnerabilities:
  - SQL injection
  - XSS (Cross-Site Scripting)
  - CSRF (Cross-Site Request Forgery)
  - Command injection
  - Path traversal

## Testing Guidelines

### Testing Philosophy

- Write tests for new features and bug fixes
- Aim for meaningful coverage, not just high percentages
- Test behavior, not implementation details
- Keep tests fast and independent

### Test Structure

```
tests/
├── unit/              # Unit tests
├── integration/       # Integration tests
├── e2e/              # End-to-end tests
└── fixtures/         # Test data and mocks
```

### Running Tests

```bash
# To be updated with actual commands
# Examples:
# npm test
# pytest
# go test ./...
# make test
```

### Test Coverage

- Aim for high coverage on critical paths
- 80%+ coverage is a good target
- 100% coverage is not always necessary or practical

## Git Workflow

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add OAuth2 authentication

Implemented OAuth2 flow with support for Google and GitHub providers.
Includes token refresh and session management.

Closes #123
```

```
fix(api): handle null response from external service

Added null checks and default values to prevent crashes when
the external API returns unexpected null values.
```

### Pull Request Guidelines

1. **Title**: Clear, descriptive summary
2. **Description**:
   - What changed and why
   - How to test
   - Any breaking changes
   - Related issues/tickets
3. **Review**: Request review from appropriate team members
4. **CI/CD**: Ensure all checks pass
5. **Merge**: Squash or merge based on team preference

## AI Assistant Guidelines

### Core Principles

1. **Read First**: Always read files before editing
2. **Preserve Style**: Match existing code style and patterns
3. **Ask When Uncertain**: Clarify requirements before implementing
4. **Test Changes**: Verify changes work as expected
5. **Document Decisions**: Explain non-obvious choices

### File Operations

- **Prefer editing** existing files over creating new ones
- **Read the full file** before making changes
- **Preserve formatting** including indentation and line endings
- **Make atomic changes** - one logical change per commit

### Code Review Before Committing

Before making a commit, verify:

- [ ] Code follows project conventions
- [ ] No security vulnerabilities introduced
- [ ] Tests pass (or are added/updated)
- [ ] No commented-out code or debug statements
- [ ] No secrets or sensitive data
- [ ] Documentation updated if needed

### Common Pitfalls to Avoid

1. **Don't assume project structure** - explore first
2. **Don't skip reading existing code** - understand before changing
3. **Don't introduce breaking changes** without discussion
4. **Don't commit unrelated changes** together
5. **Don't ignore error messages** - investigate and resolve
6. **Don't use overly complex solutions** when simple ones exist

### Tool Usage Preferences

- **File Search**: Use `Glob` for pattern matching, `Grep` for content search
- **Reading Files**: Use `Read` tool, not `cat` via Bash
- **Editing Files**: Use `Edit` tool, not `sed` via Bash
- **Writing Files**: Use `Write` tool, not redirection via Bash
- **Exploration**: Use `Task` tool with Explore agent for open-ended searches

### When to Use Task Tool

Use the specialized Task tool for:
- **Exploration**: Understanding codebase structure
- **Complex searches**: Multi-step file/pattern discovery
- **Code review**: After significant changes
- **Planning**: Breaking down complex features

### Communication Style

- Be concise and technical
- Reference specific files and line numbers: `file_path:line_number`
- Explain "why" for non-obvious decisions
- Provide examples when helpful
- Avoid emojis unless explicitly requested

## Common Tasks

### Adding a New Feature

1. Understand the requirement
2. Explore relevant existing code
3. Plan the implementation (use TodoWrite tool)
4. Implement incrementally
5. Add/update tests
6. Update documentation
7. Commit and push

### Fixing a Bug

1. Reproduce the issue
2. Locate the problematic code
3. Understand the root cause
4. Implement the fix
5. Add regression test
6. Verify the fix works
7. Commit with clear description

### Refactoring

1. Ensure tests exist for the code
2. Make small, incremental changes
3. Run tests after each change
4. Keep commits atomic and focused
5. Document any behavior changes

### Code Exploration

1. Start with high-level structure (README, main files)
2. Use Grep/Glob to find relevant code
3. Read key files completely
4. Trace through execution paths
5. Document findings for future reference

## Project-Specific Notes

### Dependencies

- To be added as project develops

### Architecture Decisions

- To be documented as they are made

### Known Issues

- To be tracked and documented

### Future Enhancements

- To be planned and prioritized

---

## Maintaining This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are adopted
- New tools or workflows are introduced
- Common issues or patterns emerge
- Onboarding feedback suggests improvements

**Maintainers**: Keep this document current and useful. Remove outdated information promptly.

**AI Assistants**: If you notice this document is out of sync with the codebase, flag it for update or update it yourself with appropriate changes.
